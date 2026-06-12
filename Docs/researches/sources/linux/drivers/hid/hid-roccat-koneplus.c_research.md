# Research: sources/linux/drivers/hid/hid-roccat-koneplus.c

## Purpose
This driver supports ROCCAT Kone[+] and Kone XTD mice. It exposes profile, macro, sensor, TCU, talk, firmware/info, and control reports through sysfs, tracks active profile state, and forwards special button reports through the ROCCAT char-device interface.

## Important APIs/Data Structures
`struct koneplus_device` stores active profile, lock, and ROCCAT char-device state. `koneplus_send_control()` selects per-profile settings or button pages. Macro-generated binary attributes cover fixed command/size pairs, while per-profile read-only attributes select one of five profile slots before reading. `struct koneplus_roccat_report` is emitted to userspace.

## Control Flow
Probe requires USB, parses and starts HID, then initializes special handling only for mouse-protocol interfaces. Initialization reads the actual profile and registers the `koneplus` class. Sysfs reads/writes require exact full-size binary access and serialize common2 USB feature reports. Setting `actual_profile` or `startup_profile` writes the profile report, updates cached state, and emits a synthetic profile event. Raw report 3 updates cached profile on profile events and forwards translated button reports, suppressing non-press quicklaunch/timer releases.

## Dependencies
The driver depends on HID, USB interface protocol checks, `hid-roccat-common.c` helpers, `<linux/hid-roccat.h>`, and `hid-roccat-koneplus.h`.

## Integration Points
`roccat_connect()` creates the class-backed sysfs and char-device integration. Generic HID still handles normal mouse input. The driver matches Kone[+] and Kone XTD IDs.

## Risks
Profile indexes are zero-based internally but many events expose one-based values. Firmware info reads ignore the return value before printing `info.firmware_version`. Exact-size sysfs access can reject partial userspace reads/writes.

## Test/Build Signals
Build validates macro-generated bin attributes and ROCCAT common symbols. Runtime testing should cover profile selection, profile-slot reads, special event forwarding, and both supported device IDs.
