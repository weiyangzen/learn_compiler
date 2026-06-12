# Research: sources/linux/drivers/video/backlight/cgbc_bl.c

## Purpose
`cgbc_bl.c` is a platform backlight driver for Congatec Board Controller attached LCD backlights. It exposes the board controller PWM duty cycle as a Linux backlight device with a 0 to 100 linear brightness range.

## Important APIs/Data Structures
The driver centers on `struct cgbc_bl_data`, which stores the parent `struct cgbc_device_data`, the device pointer, and cached brightness. Its `backlight_ops` implement `update_status` and `get_brightness`. Hardware access goes through `cgbc_command()` using command `CGBC_CMD_BLT0_PWM`, and `FIELD_GET`/`FIELD_PREP` isolate the 7-bit duty field while preserving polarity and frequency bytes.

## Control Flow
Probe gets parent MFD driver data, allocates state, reads the initial PWM setting, and registers `cgbc-backlight` with `devm_backlight_device_register()`. Brightness updates first read the current controller bytes, patch only the duty bits, write the command back, cache the returned brightness, and verify that hardware accepted the requested value.

## Dependencies
It depends on the CGBC MFD core, the backlight subsystem, platform-device binding, and Linux bitfield helpers.

## Integration Points
The parent CGBC device must populate `pdev->dev.parent` driver data. Userspace integrates through the standard backlight class sysfs attributes.

## Risks
All state changes depend on a successful read-modify-write transaction. A stale or missing parent MFD pointer would fail early or crash, and verification failure returns `-EIO`. The driver preserves non-duty bits, so unexpected firmware byte layouts could produce incorrect PWM settings.

## Test/Build Signals
Build coverage requires the CGBC MFD headers and backlight core. Runtime signals are successful initial brightness read, creation of `/sys/class/backlight/cgbc-backlight`, and error logs for failed reads, writes, or verification.
