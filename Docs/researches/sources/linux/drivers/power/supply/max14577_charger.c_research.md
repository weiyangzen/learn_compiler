# Research: sources/linux/drivers/power/supply/max14577_charger.c

## Purpose
This file implements the charger driver for Maxim MAX14577 and MAX77836 MFD devices. It programs charger defaults from device-tree data, exposes charger/battery status through a power-supply device, and provides a sysfs control for the fast-charge timer.

## Important APIs and Data Structures
`struct max14577_charger` stores the device, parent `struct max14577`, registered power supply, and parsed charger platform data.

Helpers map MUIC charger type bits, charger enable/status bits, EOC/OVP bits, and device-specific current encoding to power-supply status, charge type, online, health, and model/manufacturer properties. Initialization helpers program constant voltage, end-of-charge current, fast-charge current, fast-charge timer, OVP threshold, and charger-detection settings.

The power-supply descriptor is named `"max14577-charger"` and reports status, charge type, health, present, online, model name, and manufacturer.

## Control Flow
`max14577_charger_probe()` allocates state, gets parent MFD drvdata, parses required OF properties (`maxim,constant-uvolt`, `maxim,fast-charge-uamp`, `maxim,eoc-uamp`, `maxim,ovp-uvolt`), initializes charger registers, creates the `fast_charge_timer` sysfs file, and registers the power supply. Remove deletes the sysfs file.

Property reads query parent regmap registers via MAX14577 helpers. The fast-charge timer sysfs store parses hours and writes the timer field through `max14577_set_fast_charge_timer()`.

## Dependencies
The driver depends on the MAX14577/MAX77836 MFD core, regmap wrappers from the MFD headers, platform devices, OF properties, sysfs device attributes, and the power-supply subsystem.

## Integration Points
Platform IDs are `"max14577-charger"` and `"max77836-charger"`; OF compatibles are `"maxim,max14577-charger"` and `"maxim,max77836-charger"`. Source-local registration uses `module_platform_driver(max14577_charger_driver)`.

## Risks
All four charger configuration properties are required from OF. Incorrect current/voltage values abort probe or are clamped according to chip rules. Several TODOs remain around top-off/full handling, dead-battery charging timers, and charger error timers. The descriptor type is `POWER_SUPPLY_TYPE_BATTERY` even though the file models charger state.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, platform/OF device tables, and module metadata. Runtime signals include successful charger register initialization, readable model/manufacturer/status properties, and functional `fast_charge_timer` sysfs read/write. No source-local tests exist.
