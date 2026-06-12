# Research: sources/linux/drivers/power/supply/generic-adc-battery.c

## Purpose
Implements a generic IIO-backed battery power supply. It exposes status plus whichever measurement properties have corresponding IIO channels: voltage, current, power, and temperature.

## Important APIs/Data Structures
`struct gab` holds the registered power supply, descriptor, optional IIO channels, delayed work, cached status, and optional charged GPIO. `gab_chan_name[]` maps channel slots to expected IIO channel names; `gab_dyn_props[]` maps them to power-supply properties.

## Control Flow
Probe allocates state, dynamically builds the property list by attempting to get each IIO channel, requires at least one measurement channel, registers the battery, sets up delayed work, optionally requests an IRQ for a `"charged"` GPIO, and schedules an immediate status check. `gab_work()` derives status from `power_supply_am_i_supplied()` and charged GPIO state, then emits `power_supply_changed()` if status changed. Property reads either return cached status or read the requested IIO channel and multiply processed values by 1000.

## Dependencies
Uses platform devices, OF compatible `adc-battery`, IIO consumer APIs, optional GPIO descriptor/IRQ, devm delayed-work helpers, and power-supply core.

## Integration Points
The driver consumes external suppliers through `power_supply_am_i_supplied()` and optional IIO channels named `voltage`, `current`, `power`, and `temperature`. The power-supply name is the platform device name.

## Risks
All processed IIO values are multiplied by 1000, so channel scale assumptions must match power-supply units. Without a charged GPIO, supplied status is always charging rather than full/not charging. No periodic telemetry work is scheduled after the one-shot status update unless external power or GPIO IRQ triggers it.

## Test/Build Signals
Build uses `module_platform_driver()` and `MODULE_DEVICE_TABLE(of, ...)`. Runtime signals include probe failure with no ADC channel, dynamic property count matching available channels, charged GPIO IRQ status changes, suspend setting status unknown, and resume rechecking status after jitter.
