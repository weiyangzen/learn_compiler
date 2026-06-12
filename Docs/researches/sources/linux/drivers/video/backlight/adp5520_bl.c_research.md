# Research: sources/linux/drivers/video/backlight/adp5520_bl.c

## Purpose
This platform driver controls the ADP5520/ADP5501 MFD WLED backlight. It programs daylight/office/dark brightness thresholds, optional ambient-light auto adjustment, fade settings, and exposes extra sysfs attributes when ambient sensing is enabled.

## Important APIs and Data Structures
`struct adp5520_bl` stores the parent MFD device, platform data, mutex, cached daylight maximum, id, and current brightness. Important functions are `adp5520_bl_set`, `adp5520_bl_get_brightness`, `adp5520_bl_setup`, generic register sysfs helpers `adp5520_show`/`adp5520_store`, probe/remove, and PM suspend/resume.

## Control Flow
Probe requires platform data, registers a `BACKLIGHT_RAW` device with `ADP5020_MAX_BRIGHTNESS`, optionally creates a sysfs group for ambient-light registers, then runs setup. Setup writes max/dim registers for daylight and, if enabled, office/dark zones and ALS comparator thresholds, programs control/fade registers, and enables backlight plus dim mode. Brightness update either writes direct daylight max or, under ALS, disables auto adjust for manual nonzero nonmax brightness and re-enables auto mode at max while restoring cached daylight max. Zero brightness sets dim mode; nonzero clears it.

## Dependencies
The driver depends on `PMIC_ADP5520`, parent MFD functions `adp5520_read/write/set_bits/clr_bits`, platform data, mutexes, sysfs attribute groups, PM sleep helpers, and the backlight class.

## Integration Points
It binds to platform device `"adp5520-backlight"` and is selected by `CONFIG_BACKLIGHT_ADP5520`. Backlight sysfs controls the main brightness, while driver-created sysfs attributes expose ALS zone max/dim registers.

## Risks
The code ORs return values across register writes, which can obscure the first exact error. Extra sysfs attributes directly write device registers and accept values parsed as unsigned long without range clamping. Ambient auto-adjust semantics depend on using max brightness as the command to restore automatic mode.

## Test and Build Signals
Signals include probe with platform data, sysfs group creation/removal when `en_ambl_sens` is true, brightness transitions through 0, manual, and max, suspend forcing brightness off, resume restoring status, and register I/O error handling from the parent MFD.
