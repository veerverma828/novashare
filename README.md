<div align="center">

# NovaShare

**Encrypted peer-to-peer file sharing, straight from your browser. No accounts, no uploads to a server, no size limits.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-P2P-333333?logo=webrtc&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-8-119EFF?logo=capacitor&logoColor=white)
![Android](https://img.shields.io/badge/Android-app-3DDC84?logo=android&logoColor=white)
![Encryption](https://img.shields.io/badge/encryption-DTLS%20%2F%20SHA--256-2EC4A0)
![Status](https://img.shields.io/badge/status-active%20project-8B7CF6)

<img src="docs/images/home.png" alt="NovaShare home screen" width="860">

</div>

---

## What it is

NovaShare sends files **directly from one device to another**. You drop files in, share a short room code (or scan a QR code), and the other device receives them over an encrypted WebRTC connection. Files never pass through or get stored on a server.

It runs as a web app and as an Android app (built with Capacitor from the same React code).

## Highlights

| Capability | How it works |
|---|---|
| **Direct P2P transfer** | Files travel device to device over WebRTC data channels, encrypted with DTLS. |
| **Room codes and QR pairing** | Share a short code, or scan a QR code with the camera, to connect two devices. |
| **Files, folders and text notes** | Drag and drop files, send a whole folder, or send a quick text note. |
| **Connect and chat** | Once paired, devices can chat and keep a list of recent connections. |
| **Clipboard sync** | Share clipboard text between connected devices. |
| **Transfer history** | A local log of past transfers, which you can clear from Settings. |
| **Responsive UI** | Collapsible sidebar on desktop, bottom navigation on phones, dark theme. |
| **Android app** | Packaged with Capacitor, using native share, filesystem and haptics. |

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/connect.png" alt="Connect and chat screen with room code"></td>
    <td width="50%" valign="top"><img src="docs/images/settings.png" alt="Settings screen showing encryption details"></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Connect and chat</b><br>Your room code with copy, share and QR buttons, plus quick connect to someone else's room.</td>
    <td align="center" valign="top"><b>Settings</b><br>Transfer log controls and the encryption in use (WebRTC DTLS / SHA-256).</td>
  </tr>
</table>

<div align="center">
<img src="docs/images/mobile.png" alt="NovaShare on a phone" width="320">
<br><b>On mobile</b><br>The same app with a bottom navigation bar.
</div>

## How it works

```mermaid
flowchart LR
    A["Sender"] -- "room code / QR" --> S["Signaling (PeerJS)"]
    S -- "room code / QR" --> B["Receiver"]
    A <== "encrypted WebRTC data channel (DTLS)" ==> B
```

1. The sender opens NovaShare and gets a room code.
2. The receiver enters the code or scans the QR code.
3. A lightweight signaling server only helps the two devices find each other.
4. The files then flow directly between the devices. STUN/TURN servers are used only when a direct route is not possible.

## Tech stack

- **Frontend:** React 19, Vite, Tailwind CSS 4, lucide-react icons
- **Networking:** WebRTC through PeerJS
- **Mobile:** Capacitor 8 (Android)
- **Extras:** QR generation (`qrcode.react`) and scanning (`jsqr`)

## Getting started

```bash
npm install
npm run dev          # start the dev server
npm run build        # production web build
npm run build:app    # build for the Capacitor (Android) app
```

The `main` branch deploys to GitHub Pages through `.github/workflows/deploy.yml`.

## Privacy

NovaShare does not collect or sell personal data and has no servers that store your files. See [PRIVACY_POLICY.md](PRIVACY_POLICY.md).
