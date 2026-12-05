# NectarLink for Noctalia

NectarLink connects your Android phone and PC for cross-device sync and control. This plugin brings that integration to Noctalia: read notifications and messages, manage calls, browse photos, share files and clipboard text, and mirror or control your phone. The bar widget shows your phone's connection and battery status and opens the NectarLink panel.

This version of the plugin uses the official [NectarLink](https://github.com/thtbee/nectarlink) desktop app. Full functionality requires [local API level 2](https://github.com/thtbee/nectarlink/blob/main/docs/api.md#api-level) on `/v1`, introduced in the 0.1.7 release series.

![NectarLink panel](nectarlink/screenshot.webp)

## Installation

You need **Noctalia 5.2.0 or later** and an Android phone paired with NectarLink. No custom Android build is required.

1. Install **NectarLink Desktop** from the official [Nightly 2 (`0.1.7-nightly.2`) prerelease](https://github.com/thtbee/nectarlink/releases/tag/v0.1.7-nightly.2). Choose the Linux AppImage, `.deb`, or `.rpm` for x86-64. Start NectarLink, pair your phone, and enable **Local automation API** under **Settings → Connection**. Run NectarLink and Noctalia as the same user.
2. In Noctalia, open **Settings → Plugins → Plugin Store**, find **NectarLink** in the built-in **community** source, and enable it. These instructions apply to plugin version **1.0.0** and later.
3. In Noctalia settings, open **Panels**, select your bar, and open **Widgets**. Add the NectarLink widget (`vladikchi/nectarlink:phone`), then click it to open the plugin panel.

If **Open application** cannot find NectarLink, set **NectarLink executable** to the absolute path of the AppImage or `nectarlink-desktop` binary.

To show notifications, messages, call history or photos, enable **Notifications and messages** under **Local automation API**. With the updated plugin, stable Desktop `v0.1.6` can still show basic device and activity information, but does not support the level 2 features.

## What you can do from the panel

- **Home:** select a phone, check its battery, read notifications, and see recent activity. Ring the phone to find it, use the flashlight or Do Not Disturb, and manage Wi-Fi, Bluetooth, hotspot, and ringer mode.
- **Screen, camera, and audio:** mirror the phone's screen on your PC, open its camera to take a photo, or use it as a webcam. Play phone audio on the PC or use the phone as a PC speaker. You can also open supported video from the PC on the phone.
- **Typing and sharing:** type on your phone from your PC, send clipboard text in one click, or select multiple files to send to the selected device.
- **Messages and calls:** read SMS and notification-based chats, send SMS, reply through an active notification, browse call history, dial a number, or manage an active call.
- **Photos:** browse albums and thumbnails and request the original photo on your PC.
- **Apps and Deck:** open supported phone apps on the PC and run Deck tiles already configured in NectarLink.

Available actions depend on the phone and its Android permissions. Notification-based chats are not a full conversation history. Action buttons send requests directly, without a confirmation dialog from the plugin. Entering or selecting a number does not dial. Turning off Wi-Fi can disconnect the phone. If an action times out, the plugin does not resend it; check the phone or PC before trying again.

With the desktop API that advertises `pageCacheV2`, returning to Messages, Photos, or Apps can show the last loaded page while it refreshes. In Messages, ↻ updates the conversation list and the open chat without resetting their pages. Photos show the grid and cached previews before requesting missing thumbnails. A level 2 API without that flag uses standard page reads.

## If the panel cannot connect

- **No connection to the app:** make sure NectarLink is running, its local API is enabled, and both programs run as the same user. The plugin looks for the API file in the default profile at `~/.local/share/Nectarlink/`.
- **Phone is missing:** check pairing and connectivity in NectarLink. Use **Check connection** on the setup screen or **Refresh** on **Home** to update the panel without taking any action on the phone.
- **API feature unavailable:** check that the running Desktop build provides local API level 2. If you have just upgraded, restart Desktop and refresh the panel.
- **Notifications, messages, calls or photos are unavailable:** check the desktop privacy toggle and Android permissions. Apps hidden in NectarLink stay hidden from the plugin on desktop builds that report notification rules.
- **Phone is visible but an action is unavailable:** check Android permissions and whether your phone supports that feature.

[Plugin settings and IPC commands](nectarlink/README.md)
