# Research: sources/linux/drivers/video/backlight/adp8870_bl.c

## Purpose
This I2C driver controls the ADP8870 WLED backlight and optional independent sink LEDs. It supports five ambient-light brightness zones, PWM/sink assignment, fade control, ALS sysfs attributes, LED class integration, and PM standby handling.

## Important APIs and Data Structures
`struct adp8870_bl` stores client, backlight device, optional LED array, platform data, mutex, cached daylight max, revision, and current brightness. `struct adp8870_led` stores LED class state and deferred brightness work. Key functions are `adp8870_read/write`, `adp8870_set_bits/clr_bits`, `adp8870_led_probe/remove/setup`, `adp8870_bl_set`, `adp8870_bl_setup`, sysfs handlers for L1-L5 max/dim and ambient values, `adp8870_probe`, and PM callbacks.

## Control Flow
Probe verifies SMBus byte-data support and platform data, reads and validates manufacturer ID, allocates state, registers the backlight, optionally creates the ALS sysfs group, programs sink selection, PWM assignment, zone max/dim registers, ALS thresholds/hysteresis, comparator control, fade config, and mode bits. Brightness update writes L1 maximum directly or disables ALS for manual nonzero nonmax brightness; max brightness restores cached daylight max and re-enables comparator auto mode. Optional LEDs are registered for sinks not assigned to the backlight and update over workqueue.

## Dependencies
The driver depends on I2C SMBus, backlight core, LED class, workqueues, platform data from `linux/platform_data/adp8870.h`, and PM sleep support. Kconfig selects LED class support.

## Integration Points
It registers as I2C driver `"adp8870"`. It exposes main brightness via the backlight class, optional independent sinks via LED class devices, and ALS tuning through additional sysfs attributes on the backlight device.

## Risks
The driver is platform-data-only. Incorrect sink assignment can conflict with independent LED registration. Manual brightness and ALS zone sysfs control share comparator-auto state, so userspace can unintentionally disable automatic mode. Probe ignores the return value from optional `adp8870_led_probe`. Revision 0 requires `GDWN_DIS`, making chip revision detection operationally important.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_ADP8870`, manufacturer ID rejection for wrong devices, five-zone ALS sysfs coverage, PWM/sink assignment tests, LED class registration/removal, suspend/resume standby transitions, and brightness writes at zero/manual/max.
