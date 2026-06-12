# Research: sources/linux/drivers/video/backlight/sky81452-backlight.c

## Purpose
This file implements the Skyworks SKY81452 backlight driver. It configures current sink channels, dimming mode, protection thresholds, optional enable GPIO, and exposes both brightness and diagnostic sysfs attributes.

## Important APIs and Data Structures
`struct sky81452_bl_platform_data` carries parsed configuration: backlight name, enable GPIO, channel mask, PWM/dimming flags, phase-shift flag, short-detection threshold, and boost current limit. `sky81452_bl_ops` provides `.update_status`.

The driver adds sysfs attributes `enable`, `open`, `short`, and `fault` through `sky81452_bl_attr_group`. Register masks such as `SKY81452_CS`, `SKY81452_EN`, `SKY81452_OCP`, `SKY81452_OTMP`, `SKY81452_SHRT`, and `SKY81452_OPN` define brightness, channel, and fault semantics.

## Control Flow
Probe parses DT, initializes device configuration register 2, registers a backlight named by DT or `lcd-backlight`, stores the backlight pointer, and creates the sysfs attribute group.

`sky81452_bl_update_status()` writes brightness minus one to register 0 and enables configured current sinks when brightness is positive; otherwise it clears the enable mask. Diagnostic show callbacks read open/short/fault registers and format channel or fault strings. Remove removes sysfs attributes, sets brightness to zero, updates hardware, and deasserts the enable GPIO when present.

## Dependencies
The driver depends on a parent-provided regmap, OF parsing, GPIO consumer API, platform device probing, and the backlight core. It matches `skyworks,sky81452-backlight`.

## Integration Points
The driver is a child of a SKY81452 MFD/regmap parent. Device tree supplies `led-sources`, `skyworks,ignore-pwm`, `skyworks,dpwm-mode`, `skyworks,phase-shift`, `skyworks,short-detection-threshold-volt`, `skyworks,current-limit-mA`, optional `name`, and optional GPIO.

## Risks
The DT channel parsing loop uses `while (--num_entry)`, which skips element 0 and is a potential channel-mask bug in this snapshot. Probe-created pdata is not installed as platform data, but update/remove fetch `dev_get_platdata()`, creating a risk of NULL dereference unless platform data is supplied elsewhere. The source also contains duplicated error logging. Sysfs output uses string concatenation into caller buffers; the bounded channel count keeps this small.

## Test and Build Signals
Build with OF, regmap, GPIO, and backlight support. Runtime validation should check probe with and without `led-sources`, brightness enable/disable, remove-time GPIO disable, each diagnostic sysfs file, invalid current-limit/short-threshold rejection, and static analysis around pdata ownership.
