# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int3406_thermal.c

## Purpose
This driver exposes an ACPI `INT3406` display thermal participant as a backlight cooling device. It translates thermal cooling states into firmware brightness levels and then into the native raw backlight scale.

## Important APIs/Data Structures
`struct int3406_thermal_data` stores brightness limits, the ACPI handle, ACPI video brightness table, raw backlight device, and thermal cooling device. The conversion macros `ACPI_TO_RAW()` and `RAW_TO_ACPI()` map 0-100 ACPI brightness percentages to raw backlight values. The cooling ops are `get_max_state`, `get_cur_state`, and `set_cur_state`.

## Control Flow
Probe obtains the raw backlight device, reads ACPI video levels, derives lower and upper brightness bounds from `DDDL` and `DDPC`, registers a cooling device named by ACPI BID, installs a notify handler, and stores driver data. Setting state indexes downward from `upper_limit`, converts the selected ACPI level to raw brightness, and calls `backlight_device_set_brightness()`. Notifications with event `0x80` refresh brightness limits.

## Dependencies
The file depends on ACPI video brightness support, the backlight subsystem, thermal cooling-device registration, and firmware methods `DDDL` and `DDPC`.

## Integration Points
The cooling device can be bound to thermal zones by thermal policy. It relies on the native graphics/backlight driver exposing a `BACKLIGHT_RAW` device.

## Risks
Remove unregisters the cooling device and frees brightness levels but does not remove the ACPI notify handler installed in probe. Brightness mapping is approximate because ACPI levels and raw backlight levels are not one-to-one. Missing raw backlight support prevents probe.

## Test/Build Signals
Build coverage needs ACPI video and backlight headers. Runtime signals include a cooling device for `INT3406`, state changes adjusting panel brightness, and refreshed state range after brightness-limit notifications.
