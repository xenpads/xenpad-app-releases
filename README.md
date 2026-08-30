# XENPAD desktop app — releases

Installers for the XENPAD utility live here, and nothing else. The application
source is not public; the firmware is, at
[xenpad-firmware](https://github.com/xenpads/xenpad-firmware).

## Download

**[Latest release](../../releases/latest)** — macOS 11 or newer, one universal
build for both Apple Silicon and Intel.

Windows and Linux are not built yet.

## What it is

XENPAD is a physical USB button with a full-colour indicator. It works in both
directions: pressing it runs something on your computer, and an event from
outside — a failed build, an alert, a mention — lights the button. The utility
is what connects the two.

The device works without it: shortcuts stored in the button's own flash keep
firing whether the app runs or not. The utility adds everything else — gestures
mapped to actions, per-application profiles, and incoming alerts.

More at [xenpads.com](https://xenpads.com).

## Verifying what you downloaded

Builds are signed with an Apple Developer ID and notarized by Apple, so macOS
opens them without warnings. If you want to check rather than trust:

    spctl -a -t install -vv XENPAD-<version>-universal.dmg

The answer should name `Essotek, TOV (79FD6WJMF9)` and say `source=Notarized
Developer ID`. Anything else means the file is not the one published here.

## Reporting problems

Open an issue here. Please include the app version, your macOS version, and the
firmware version shown on the device card in the app.
