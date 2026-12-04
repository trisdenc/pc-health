# PC Health by Trisden

Free Windows 10 and 11 diagnostics: finds out why your PC stutters, crashes or slows down, names the cause in plain English, and fixes what it safely can.

**[Download the latest version](https://github.com/trisdenc/pc-health/releases/latest/download/PcHealth-x64.msi)** (64-bit Windows 10 version 2004 or later, or Windows 11)

This repository holds the installers and the update feed. PC Health checks it for new versions and offers a one-click update from inside the app.

## Installing

Run `PcHealth-x64.msi`. The installer isn't code-signed yet, so Windows SmartScreen may say "Windows protected your PC": click **More info**, then **Run anyway**. PC Health installs to Program Files with a Start-menu shortcut and uninstalls from Apps & features.

## Release files

Each release has:

- `PcHealth-x64.msi`: the installer.
- `latest.json`: version, download link, SHA-256 checksum and notes, read by the app's update check.
