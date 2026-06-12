# Research: sources/linux/drivers/hid/hid-roccat-isku.c

## Purpose
This driver supports ROCCAT Isku and Isku FX keyboards. It exposes numerous binary sysfs files for key maps, macro storage, lighting, talk/talkfx, reset/control, and info, tracks the active profile, and forwards special button reports through the ROCCAT char-device interface.

## Important APIs/Data Structures
`struct isku_device` holds active profile, lock, char-device minor, and claim state. Generated binary attributes use Isku command/size constants from the header. `isku_roccat_report` is the userspace event payload. `isku_report_button` identifies button report number 3 and profile events.

## Control Flow
Probe parses and starts HID, then `isku_init_specials()` only binds special handling to protocol 0. It allocates device state, reads the actual profile, and registers the `isku` class with ROCCAT char-device support. Sysfs binary access allows reads/writes up to the declared real size and sends writes with status polling. Writing `actual_profile` updates the device, local profile cache, and emits a synthetic ROCCAT profile event. Raw events update profile state when report 3 reports a profile event, then forward translated reports when claimed.

## Dependencies
The file depends on HID, USB interface protocol inspection, the ROCCAT common helpers, `<linux/hid-roccat.h>`, and `hid-roccat-isku.h`.

## Integration Points
The driver registers its class during module init and exposes class device attributes via `roccat_connect()`. Generic HID remains responsible for normal keyboard input; this code handles vendor configuration and notification reports.

## Risks
Partial binary sysfs reads/writes are allowed with `count <= real_size`, unlike many sibling drivers that require exact size. The actual-profile setter emits an event regardless of whether userspace has successfully opened/claimed the char device. Protocol filtering must stay aligned with the USB interface layout.

## Test/Build Signals
Build validates macro-generated sysfs attributes and ROCCAT common linkage. Runtime testing should cover binary attribute read/write sizes, profile changes, special report forwarding, and both Isku device IDs.
