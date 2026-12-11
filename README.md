# Bypath-releases

A client for Windows and Android built on [Xray-core](https://github.com/XTLS/Xray-core), with [Mihomo](https://github.com/MetaCubeX/mihomo) as a second core for TUIC and AmneziaWG.

|  Platform  |  Version  | Download |
|------------|-----------|----------|
| Windows 10+, x64 | 2.1.1 | [Bypath-2.1.1.msi](../../releases/tag/v2.1.1) |
| Android 8.0+, arm64 | 2.1.1 | [Bypath-2.1.1.apk](../../releases/tag/android-v2.1.1) |

All releases: [Releases](../../releases)

## Features

- VLESS (REALITY / TLS), VMess, Trojan, Shadowsocks (AEAD and 2022), Hysteria2, WireGuard, TUIC, AmneziaWG.
- Subscription links and whole config files: JSON (Xray, sing-box), YAML (Clash, Mihomo), WireGuard (.conf).
- Per-app and per-site routing, ad blocking.
- Automatic fallback between profiles and servers.
- Selected apps are cut off if the server connection drops; DNS follows the routing rules.
- Self-check and a live connection log.
- Interface in Russian, English and Chinese.

## Privacy

No telemetry, no accounts. Links and subscriptions are stored only on your device, encrypted: Windows DPAPI on the PC, Android Keystore (AES-256-GCM) on the phone.

## Install

1. Download `Bypath-<version>.msi` from the [latest release](../../releases/latest).
2. Verify the checksum against the one in the release notes. Open the folder with the downloaded file, click the address bar, type `powershell` and press Enter. In the PowerShell window run, replacing `<version>` with the version you downloaded:
   ```powershell
   Get-FileHash .\Bypath-<version>.msi
   ```
If the `Hash` value does not match, do not install.
3. Run the installer. It is not code-signed, so SmartScreen may warn you: "More info" → "Run anyway".

### Android

1. Download `Bypath-<version>.apk` from the [Android release](../../releases/tag/android-v2.1.1).
2. Verify the checksum against the one in the release notes (the same `Get-FileHash` command works for the APK).
3. Open the APK on the phone and allow installation from unknown sources when asked. For protection against the system killing the app, enable "Always-on VPN" in the phone settings.

## Disclaimer

Bypath is a client application only. It does not include any servers and does not offer server access or any paid services. Users are responsible for obtaining or setting up their own servers and for complying with the laws applicable in their jurisdiction when using the app.

## Issues

Report problems in [Issues](../../issues). Never attach links, subscriptions or screenshots showing your server address.
