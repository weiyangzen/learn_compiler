# Research: sources/linux/drivers/power/supply/da9030_battery.c

## Purpose
Implements a Dialog DA9030 PMIC battery charger and battery monitor using platform data. It controls charger enablement, monitors ADC-derived voltage/current/temperature thresholds, reports battery properties, and handles PMIC events.

## Important APIs/Data Structures
`struct da9030_charger` owns the power-supply descriptor, parent MFD device, ADC snapshot, delayed monitor work, platform battery info, converted thresholds, charge current/voltage settings, charger status fields, notifier block, low/critical callbacks, and optional debugfs file. `struct da9030_battery_thresholds` stores register-space limits.

## Control Flow
Probe validates platform data and charge settings, converts thresholds, initializes PMIC threshold and ADC registers, starts periodic monitor work, registers for DA9030 charger and battery events, registers the battery power supply, and creates debugfs. The monitor work calls `da9030_charger_check_state()`, which updates ADC/status, enables charging when an external charger is present and battery voltage is below start threshold, stops at charge-stop threshold or fault limits, and adjusts VBAT monitor thresholds. Notifier events reschedule monitoring, invoke low/critical callbacks, or disable charging.

## Dependencies
Depends on DA903x MFD helpers (`da903x_read`, `da903x_write`, notifier APIs), platform data structures, power-supply core, delayed work, and optional debugfs.

## Integration Points
The registered battery descriptor is populated from `struct power_supply_info` in platform data. PMIC events consumed include charger detect, VBAT monitor, charge over-current, and battery temperature.

## Risks
This driver is platform-data centric and lacks firmware-node parsing. Charger control writes raw computed register fields, so invalid board data can create unsafe thresholds; probe performs only limited validation. Several MFD I/O calls in status update paths do not propagate errors, which can leave cached state misleading.

## Test/Build Signals
Build registration is `module_platform_driver()` with driver name `"da903x-battery"`. Runtime validation should inspect debugfs `charger`, power-supply status/health/current/voltage, notifier response to PMIC events, monitor interval behavior, and removal disabling charging.
