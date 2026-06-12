# Research: sources/linux/drivers/hid/hid-roccat-arvo.c

## Purpose
This driver supports the ROCCAT Arvo keyboard's profile, mode-key, key-mask, button programming, info access, and special macro-key event forwarding through the ROCCAT char-device layer.

## Important APIs/Data Structures
The driver uses `struct arvo_device` for lock, active profile, char-device minor, and claim state. Sysfs attributes include `mode_key`, `key_mask`, `actual_profile`, binary `button`, and binary `info`. `arvo_class` supplies these attributes to `roccat_connect()`.

## Control Flow
Probe requires USB, parses and starts HID, then calls `arvo_init_specials()`. Keyboard-protocol interfaces are ignored; the non-keyboard interface allocates `struct arvo_device`, reads the actual profile, and registers a ROCCAT char device. Sysfs show/set paths serialize feature-report traffic with `arvo_lock`. Raw events of exactly three bytes are decoded as `struct arvo_special_report`, converted into `struct arvo_roccat_report`, and submitted to userspace when the char device is claimed.

## Dependencies
The file depends on HID core, USB interface protocol checks, `hid-roccat-common.c` helpers, `<linux/hid-roccat.h>`, and structures/constants from `hid-roccat-arvo.h`.

## Integration Points
Generic HID still handles the keyboard. This driver's special interface provides vendor configuration through sysfs and event forwarding through `roccat_report_event()`. Module init registers a class before the HID driver and unwinds on failure.

## Risks
Only non-keyboard protocol interfaces get driver data; raw-event paths must tolerate null state. Sysfs setters accept numeric values without tight range checks except profile range. Event parsing assumes all three-byte reports on the special interface match the Arvo special-report format.

## Test/Build Signals
Build validates class registration, bin attributes, and ROCCAT helper linkage. Runtime testing should verify sysfs feature report reads/writes, active profile changes, and macro-key events delivered on the ROCCAT char device.
