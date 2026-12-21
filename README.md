# Waydroid images for LuneOS

Android images for [Waydroid](https://waydro.id) as LuneOS runs it, and the
OTA channel that points Waydroid at them.

The images are LineageOS 24.2 (Android 17), built from the `LuneOS-17.0`
branches of the webOS-ports forks of the Waydroid projects; the manifests are
in `android_vendor_waydroid`, `manifest_scripts/manifests-37`. They are
userdebug builds signed with test keys, without Google apps.

The zips are release assets (see Releases). This repository holds the channel:

- `system/lineage/waydroid_<arch>/<type>.json`: the system images
- `vendor/waydroid_<arch>/<vendor type>.json`: the vendor images; every
  vendor type (`MAINLINE`, `HALIUM_9` ... `HALIUM_17`) gets the same image

`<arch>` is `arm`, `arm64` or `arm64_only` (64-bit CPUs without 32-bit
support, such as the Pixel 9a). `waydroid_x86_64` points at upstream
Waydroid's LineageOS 20 images, as there is no Android 17 build for it yet.

LuneOS installs `/usr/share/waydroid-extra/channels.cfg` with

```
[channels]
system_channel = https://raw.githubusercontent.com/webOS-ports/waydroid-images/main/system
vendor_channel = https://raw.githubusercontent.com/webOS-ports/waydroid-images/main/vendor
```
