# Research: sources/linux/drivers/net/usb/cdc_subset.c

## Purpose
This file provides a minimal `usbnet` driver for "CDC subset" USB networking links: simple host-to-host cables, PDA/device firmware, and bootloader or gadget modes that exchange raw Ethernet frames over bulk endpoints without CDC ECM descriptors, altsettings, or vendor runtime control. Its design goal is broad hardware compatibility with minimal framing and minimal control traffic.

## Important APIs/Data Structures
There is no private runtime data structure in this file. Behavior is encoded in conditional `driver_info` instances selected by Kconfig options, including `ali_m5632_info`, `an2720_info`, `belkin_info`, `epson2888_info`, `kc2190_info`, `linuxdev_info`, `yopy_info`, and `blob_info`. `always_connected()` is used for PDA-style devices where presence implies link. `m5632_recover()` performs a USB device reset for ALi M5632 recovery.

## Control Flow
The `products[]` table is built conditionally from enabled hardware options. Each entry maps a VID/PID to the matching `driver_info`; generic probe, disconnect, suspend, and resume are handled by `usbnet`. For most devices, the `driver_info` only provides a description and `FLAG_POINTTOPOINT`. Some entries supply fixed endpoint numbers, a permanent connected check, or a recovery callback.

The module's USB driver uses `dummy_prereset()` and `dummy_postreset()` returning success, which allows reset paths to pass through without device-specific pre/post handling. Runtime packet flow uses `usbnet` defaults: packets are raw Ethernet frames, not extra-framed, and transfers terminate with short packets rather than host-sent zero-length packets.

## Dependencies
The file depends on `usbnet`, USB core matching, netdevice and Ethernet headers, and Kconfig symbols controlling which hardware blocks compile. It intentionally avoids CDC descriptor parsing and vendor requests except for the optional M5632 reset recovery.

## Integration Points
The integration point is the `cdc_subset_driver` registered with `module_usb_driver()`. It feeds device-specific `driver_info` into `usbnet_probe()`. Kconfig determines whether any hardware IDs are compiled; if none are selected, the file emits a preprocessor warning.

## Risks
The driver intentionally lacks link handshakes, EEPROM/MAC management, and peer reset protocols, so unplug/replug behavior for host-to-host cables can be poor. Some Windows peer drivers use incompatible proprietary framing, so raw CDC subset interop is limited. Conditional compilation means behavior and even the device table vary by configuration. Fixed endpoint hints for some devices must match descriptors or `usbnet_get_endpoints()` behavior.

## Test/Build Signals
Build signals include compiling with at least one relevant `CONFIG_USB_*` hardware symbol and no missing `driver_info` references. Runtime signals include successful binding of selected VID/PID entries, raw Ethernet frame exchange through generic `usbnet`, stable behavior across suspend/resume, ALi M5632 reset recovery when configured, and confirmation that no report/checklist state was changed by this research-only work.
