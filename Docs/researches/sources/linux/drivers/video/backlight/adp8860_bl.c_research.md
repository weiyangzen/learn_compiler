# Research: sources/linux/drivers/video/backlight/adp8860_bl.c

## Purpose
This I2C driver supports ADP8860/ADP8861/ADP8863 WLED backlight devices and optional independent sink LEDs. It handles chip identification, ambient-light zones, brightness control, sysfs ALS attributes, PM standby, and LED class registration.

## Important APIs and Data Structures
`struct adp8860_bl` holds the I2C client, backlight device, optional LED array, platform data, mutex, cached daylight max, revision, brightness, and feature flags. `struct adp8860_led` wraps `led_classdev`, work item, client, target brightness, id, and flags. Important routines include `adp8860_read/write`, `adp8860_set_bits/clr_bits`, LED probe/remove/setup/work, `adp8860_bl_set`, `adp8860_bl_setup`, ALS sysfs handlers, `adp8860_probe`, and PM suspend/resume.

## Control Flow
Probe verifies SMBus byte-data support and platform data, reads manufacturer/revision, enables feature flags according to chip variant, registers a raw backlight device, optionally creates an ALS sysfs group, programs sink assignment, zone max/dim registers, comparator thresholds, fade settings, and mode bits, then updates brightness. Optional LED setup registers independent sinks not assigned to the backlight and updates LED brightness asynchronously through workqueue I2C writes.

## Dependencies
The driver depends on I2C SMBus byte data, backlight core, LED class, workqueues, platform data from `linux/platform_data/adp8860.h`, and PM sleep helpers. Kconfig selects `NEW_LEDS` and `LEDS_CLASS`.

## Integration Points
It registers as an I2C driver for `"adp8860"`, `"adp8861"`, and `"adp8863"`. Backlight brightness uses the backlight class; independent sinks integrate with the LED class. ALS zone control is exposed through driver-created sysfs attributes.

## Risks
LED probe failure is ignored by main probe after backlight initialization. Some register write sequences use `ret |=`, which can hide exact failing operations. Platform data controls sink assignment; incorrect overlap between LEDs and backlight returns `-EBUSY`. Manual brightness below max disables ALS auto mode until max brightness or sysfs zone zero re-enables it.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_ADP8860`, probing all supported IDs, ALS enabled/disabled configurations, LED sink registration and cleanup, suspend clearing `NSTBY`, resume setting `NSTBY | BLEN`, and sysfs brightness/ambient zone behavior.
