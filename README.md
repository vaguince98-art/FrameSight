# FrameSight

**A lightweight, real-time CPU/GPU frametime overlay that works on any game — flat-screen (2D) and VR alike.**

FrameSight shows your live CPU and GPU frame times on top of any game,
color-coded against your target refresh rate, so you can see at a glance
whether your performance holds up, and spot stutters the moment they happen.

It works with **any game**, automatically. No per-game setup, no game list to
maintain — FrameSight detects whatever you're running on its own.

---

## Features

- **Works everywhere** — any game, flat-screen (2D) **and** VR, with no setup.
- **Live CPU & GPU frametimes** (in ms), color-coded: green = within your
  target, orange = reprojection range, red = over budget.
- **Automatic game detection** — works on any title, no configuration.
- **History graphs** that keep peaks visible, so micro-stutters and freezes
  stand out even minutes later.
- **Headroom display** — how much frame budget you have left.
- **Session stats** — duration, average & minimum FPS, worst CPU/GPU spikes.
- **Colored window border** for instant at-a-glance status.
- **Target refresh rate selector** with reprojection (half-rate) support.
- **Headset refresh-rate reference** for popular VR headsets.
- **Compact mode** — a tiny, semi-transparent one-line readout.
- **Fully English UI**, no telemetry, no account, 100% local.

---

## Requirements

- Windows 10 or 11 (64-bit)
- Administrator rights (see below)

---

## How to use

1. **Download** the latest release and unzip it anywhere.
2. **Run `FrameSight.exe`.** It will ask for administrator rights — this is
   required (see "Why administrator?" below). Accept the prompt.
3. The panel shows **"Waiting for a game..."**.
4. **Launch any game.** FrameSight detects it automatically and starts showing
   live stats.
5. Set your **target refresh rate** with the - / + buttons to match your
   display or headset. Toggle **Reproj** if you use motion reprojection.
6. The window border turns **green** (within budget) or **red** (over budget).
7. Use the **-** button for a tiny compact readout.

> **Tip:** Don't cap your FPS while measuring — a cap hides your true headroom.

---

## Using FrameSight in VR

FrameSight is a desktop window. To see it inside your headset:

### Pimax / native OpenXR (no SteamVR)
Use **DesktopXR** (a free native OpenXR layer by SimVRRacing, available from
Pimax). It mirrors a screen into your headset with minimal performance cost,
and lets you pin FrameSight in your cockpit. Put FrameSight on a dedicated
screen (a second monitor or a virtual display) and have DesktopXR mirror it.

### Any SteamVR headset
Any SteamVR desktop-overlay tool (e.g. OVR Toolkit, XSOverlay) can pin the
FrameSight window in your play space.

---

## Why administrator?

FrameSight relies on **PresentMon** (by Intel) to read frame timing data.
PresentMon requires administrator privileges to access the performance
counters. **That is the only reason** FrameSight asks for elevation.

## Privacy

FrameSight collects **nothing**, sends **nothing**, and connects to **no
server**. Everything runs locally on your PC. No telemetry, no account, no
internet connection needed.

## "Unknown publisher" warning

FrameSight is not code-signed (signing certificates are expensive for a free
hobby project). Windows SmartScreen may show an "unknown publisher" warning on
first launch. If you downloaded FrameSight from the official release page, you
can click **More info -> Run anyway**.

---

## Credits

FrameSight is built on **PresentMon** by Intel Corporation, used under the MIT
License. See `THIRD-PARTY.txt` for the full license text and notices.

## Support

FrameSight is **free**. If it helps you, you can support its development here:
**[ your Ko-fi / donation link ]**

## License

MIT — see `LICENSE`. © 2026 Vaguince
