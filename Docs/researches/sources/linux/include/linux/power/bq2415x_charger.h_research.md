# Research: sources/linux/include/linux/power/bq2415x_charger.h

## Purpose
Defines platform data and charger mode names for TI bq2415x charger chips.

## Important APIs/data structures
`enum bq2415x_mode` describes off, unknown 100 mA, USB host/hub 500 mA, dedicated charger, and boost modes. `struct bq2415x_platform_data` supplies current limit, weak battery voltage, regulation voltage, charge current, termination current, sense resistor value, and optional `notify_device` power-supply name.

## Control flow
Board data seeds the charger driver with default limits. The driver may later expose sysfs changes, use the sense resistor to calculate charge/termination current, and use `notify_device` for automode current notifications.

## Dependencies
This standalone header relies on integer and pointer types available to includers; it does not include `power_supply.h` directly.

## Integration points
It integrates board files or platform data with the bq2415x charger driver and the power supply class through the named notification device.

## Risks
A value of `-1` means use chip default; callers must not confuse that with zero. Non-positive `resistor_sense` disables current programming, and automode depends on timely `POWER_SUPPLY_PROP_CURRENT_MAX` updates from the notification supply.

## Test/build signals
Build the charger driver with platform data users. Runtime tests should cover each mode, default-value handling, invalid sense resistor, sysfs limit updates, and automode notification.
