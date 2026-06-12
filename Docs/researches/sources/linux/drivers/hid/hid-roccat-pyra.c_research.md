# Research: sources/linux/drivers/hid/hid-roccat-pyra.c

## Purpose
This driver supports wired and wireless ROCCAT Pyra mice. It exposes settings, profile settings/buttons, info/control, active CPI/profile, firmware version, and translates selected button reports into ROCCAT char-device events.

## Important APIs/Data Structures
`struct pyra_device` stores active profile/CPI, five cached `pyra_profile_settings`, a lock, and char-device state. `pyra_send_control()` selects profile pages. `pyra_settings` stores startup profile. `struct pyra_roccat_report` is the event payload sent to userspace.

## Control Flow
Initialization reads current settings and all five profile settings, then derives active profile/CPI. Sysfs reads/writes are exact-size common2 transfers; per-profile read-only files first send a control selector. Writing `settings` validates startup profile, writes hardware settings with status, updates cached profile/CPI, and emits a profile event. Raw report 3 updates active profile or CPI and forwards profile/CPI/macro/shortcut/quicklaunch press events to the ROCCAT char device.

## Dependencies
The file depends on HID, USB, common2 helpers, ROCCAT char-device APIs, and `hid-roccat-pyra.h`.

## Integration Points
Only mouse-protocol interfaces get special state and char-device registration. Generic HID input is left in place. Both wired and wireless Pyra IDs match, though the source notes the wireless variant was not tested.

## Risks
The `PYRA_BIN_ATTRIBUTE_R` macro contains `.size_new`, which is suspicious compared with normal `struct bin_attribute` `.size`; this source may depend on local compatibility or be a build risk. Actual profile sysfs reads directly query device settings but ignore the common2 return code before emitting. Profile ranges mix zero-based settings with one-based event values.

## Test/Build Signals
Build is especially important because of the `size_new` field in a macro. Runtime testing should cover settings writes, profile reads, active CPI updates, and report translation on wired and wireless IDs.
