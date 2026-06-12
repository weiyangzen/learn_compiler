# Research: sources/linux/drivers/power/supply/da9052-battery.c

## Purpose
Provides a Dialog DA9052 PMIC battery power-supply driver. It reports charger presence, battery status, health, voltage, current, capacity, temperature, and technology using DA9052 status registers and ADC readings.

## Important APIs/Data Structures
`struct da9052_battery` holds the DA9052 MFD pointer, registered power supply, notifier block for USB current limit changes, charger type, status, and health. Capacity is computed from a static voltage-versus-capacity table with temperature reference rows.

## Control Flow
`da9052_bat_probe()` allocates state, initializes status fields, installs PMIC IRQ handlers for temperature, DCIN/VBUS detect/remove, and charge-end events, then registers `da9052-bat`. Property reads first check battery presence through temperature sanity, then compute requested values. `da9052_bat_check_status()` reads status registers, determines whether DCIN or VBUS is selected/detected, and uses charge-end and current readings to distinguish charging from not charging. IRQs update status and call `power_supply_changed()` for relevant events.

## Dependencies
Uses DA9052 MFD register APIs, DA9052 ADC helpers, regmap IRQ mapping, platform data, power-supply core, and PMIC IRQ helper wrappers.

## Integration Points
Registered as platform driver `"da9052-bat"` with platform alias. It can participate in APM through DA9052 platform data. The USB current notifier changes `DA9052_ISET_REG` when a valid current limit is requested and the charger is active.

## Risks
Presence detection treats very high temperature as illegal battery state, so thermistor faults can make most properties return `-ENODEV`. Capacity estimation depends on fixed tables and a suspicious table-index branch, which may misclassify temperatures. Current reads are invalid while discharging. IRQ cleanup must match the successfully requested IRQ range during probe failure.

## Test/Build Signals
Build hook is `module_platform_driver()` and `MODULE_ALIAS("platform:da9052-bat")`. Runtime signals include IRQ-triggered uevents, capacity interpolation across voltage/temperature, online/status transitions for DCIN/VBUS changes, and writable USB current notifier behavior.
