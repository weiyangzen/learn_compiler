# Research: sources/linux/drivers/video/backlight/aat2870_bl.c

## Purpose
This platform driver controls the AnalogicTech AAT2870 backlight block through the parent MFD core. It exposes a raw backlight device and maps user brightness to the chip's current register and channel enable register.

## Important APIs and Data Structures
`struct aat2870_bl_driver_data` stores the platform device, backlight device, enabled channel mask, max current code, and cached brightness. Important functions are `aat2870_brightness`, `aat2870_bl_enable`, `aat2870_bl_disable`, `aat2870_bl_update_status`, `aat2870_bl_probe`, and `aat2870_bl_remove`.

## Control Flow
Probe requires platform data and the expected platform device id `AAT2870_ID_BL`, allocates state, registers a `BACKLIGHT_RAW` device, applies platform-data defaults for channels, max current, and max brightness, sets initial brightness to max, and calls update. Update validates brightness, writes scaled current to `AAT2870_BLM`, disables all channels at zero, and enables selected channels when transitioning from off to nonzero. Remove forces brightness to zero and updates hardware.

## Dependencies
The driver depends on `MFD_AAT2870_CORE`, platform data from `<linux/mfd/aat2870.h>`, parent MFD `struct aat2870_data` callbacks, platform devices, and the backlight class.

## Integration Points
It registers the platform driver `"aat2870-backlight"` at `subsys_initcall`, so it can bind early to MFD-created children. It uses `devm_backlight_device_register` and the parent MFD `write` callback for register I/O.

## Risks
The driver has no device-tree parser and fails without platform data. Brightness scaling uses `(max_current - 1) / max_brightness`, so invalid platform values could reduce range or cause division issues if max brightness were zero, though probe defaults it to 255 when absent. It only enables channels on off-to-on transitions.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_AAT2870`, successful binding to an AAT2870 MFD child with id `AAT2870_ID_BL`, sysfs brightness writes at 0 and max, channel mask behavior, and suspend/resume because `BL_CORE_SUSPENDRESUME` is set.
