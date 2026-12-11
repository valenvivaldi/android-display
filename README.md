# android-display

Turn your Android tablet into a wireless extended display for macOS, with touch and S Pen pressure support.

## Features

- **Wireless Extended Display** — Creates a real macOS virtual display on your Android tablet over WiFi
- **USB Mode** — Also supports USB connection via ADB reverse forwarding for lower latency
- **Touch Input** — Tap, drag, scroll, long-press right-click, double-tap on the extended display
- **S Pen Pressure** — Samsung S Pen pressure and tilt data mapped to macOS tablet events for drawing apps
- **Auto Discovery** — mDNS/Bonjour zero-config, Android app finds your Mac automatically
- **Hardware Encoding** — H.264 via VideoToolbox (Mac) and MediaCodec (Android), low latency
- **Adjustable Quality** — 8M / 4M / 2M / 1M bitrate selector

## Architecture

```
Mac (Go + CGo Server)                    Android (Kotlin Client)
┌──────────────────────┐    WiFi/UDP    ┌──────────────────────┐
│ CGVirtualDisplay     │───────────────▶│ VideoReceiver        │
│ (private API)        │                │                      │
│                      │                │ MediaCodec H.264     │
│ CGDisplayStream      │                │ Decode               │
│ (screen capture)     │                │                      │
│                      │                │ SurfaceView          │
│ VideoToolbox H.264   │                │ (fullscreen display) │
│ (hw encode)          │                │                      │
│                      │◀───────────────│ TouchCollector       │
│ CGEvent / CGTablet   │    TCP         │ (finger + S Pen)     │
│ (input injection)    │                │                      │
│                      │                │ TouchSender (TCP)    │
│ Bonjour mDNS         │   mDNS        │ NSD Discovery        │
│                      │◀─────────────▶│                      │
└──────────────────────┘                └──────────────────────┘
```

## Requirements

### Mac (Server)
- macOS 12.3+ (Monterey or later)
- Xcode Command Line Tools (`xcode-select --install`)
- Go 1.21+

### Android (Client)
- Android 10+ (API 29+)
- Android Studio (to build the APK)
- Recommended: Samsung tablet with S Pen for pressure support

## Build

### Mac Server

```bash
cd server
go build -o android-display-server ./cmd/server
```

### Android Client

Open the `client/` directory in Android Studio and build the APK, or:

```bash
cd client
./gradlew assembleDebug
```

Install the APK on your Android device:

```bash
adb install client/app/build/outputs/apk/debug/app-debug.apk
```

### Mac App (optional)

`mac-app/` is a SwiftUI front-end that bundles the server, picks the streamed resolution (as a fraction of the device screen) and bitrate, shows connection status, and stops the server on quit:

```bash
mac-app/build.sh   # installs ~/Applications/AndroidDisplay.app
```

Grant the app Accessibility and Screen Recording permission. `build.sh` signs with a local `AndroidDisplay Local Signing` certificate when it exists in the keychain, so the grants survive rebuilds; otherwise it signs ad hoc and macOS asks again after each build. The server log is at `~/Library/Logs/AndroidDisplay.log`.

Each phone's display keeps a stable identity and its last position (System Settings → Displays → Arrange), saved per phone in `~/Library/Application Support/AndroidDisplay/display-origins.json` and restored on its next connection.

You can connect several phones at once; each one is its own monitor. In the Mac app, every phone that has connected is listed with its own resolution and quality, plus a default for phones without their own. The choices are stored in `device-settings.json` next to it and apply the next time that phone connects.

By default a touch moves the Mac's real cursor to the phone's display, which takes the cursor away from you. The Mac app's **Toque** setting offers two alternatives: *devolver el cursor al terminar* (it still jumps, then goes back) and *sin mover el cursor (experimental)*, where each touch goes only to the app under the finger and the cursor stays where it is. The experimental mode relies on private macOS APIs, was only tried on macOS 26.2 against a test window, and some apps (Chrome, games) may ignore it. It applies the next time the phone connects.

## Usage

1. **Start the Mac server** (or open `AndroidDisplay.app`):
   ```bash
   ./server/android-display-server -scale 0.75 -bitrate 4000000
   ```
   `-scale` (0.25–1, default 1) sets the streamed resolution relative to the device's native screen; `-bitrate` defaults to 8 Mbps. They are the fallback for phones with no setting of their own (see `device-settings.json`, written by the Mac app). The Android app only reports its native resolution.

2. **Open the Android app** on your tablet — it will auto-discover the Mac via mDNS

3. **Tap to connect** — the tablet becomes an extended display

4. **Drag windows** from your Mac to the extended display

### USB Mode

For lower latency, connect your Android device via USB:

1. Enable USB debugging on your Android device
2. Connect via USB cable
3. Start the server (it sets up ADB reverse forwarding for every attached device, and for phones plugged in later)
4. Open the Android app and connect

### Android TV / Chromecast with Google TV

The same APK runs on Android TV and shows up in the TV launcher. A TV has no touchscreen, so it is a display only (no touch input), and it connects over WiFi: pick WiFi, the server is found by mDNS, and press OK on Connect (the remote's D-pad moves between the controls; OK on the IP field opens the on-screen keyboard). Back should leave the display (not tried on a TV).

1. On the TV: Settings > System > About, press OK on "Android TV OS build" 7 times, then Settings > System > Developer options > turn on USB debugging (this also enables network ADB).
2. `adb connect <tv-ip>:5555` (accept the prompt on the TV), then `adb -s <tv-ip>:5555 install -r client/app/build/outputs/apk/debug/app-debug.apk`.
3. Open the app from the TV's app list, or `adb shell monkey -p com.androidmac.client.legacy 1`.

The virtual display is created at the TV's resolution (1080p or 4K, whatever the TV reports), so a lower `scale` in the Mac app helps over WiFi.

## Protocol

| Channel       | Protocol | Direction     | Purpose                    |
|---------------|----------|---------------|----------------------------|
| Video Stream  | UDP      | Mac → Android | Low-latency H.264 video    |
| Touch Events  | TCP      | Android → Mac | Reliable touch/pen input   |
| Control       | TCP      | Bidirectional | Handshake, config          |
| Discovery     | mDNS     | LAN broadcast | Auto-discover Mac server   |

## Known Limitations

- Uses `CGVirtualDisplay` private API — may break on future macOS updates
- WiFi 5GHz recommended for best streaming quality
- macOS may require Screen Recording permission for screen capture

## License

[Apache License 2.0](LICENSE)
