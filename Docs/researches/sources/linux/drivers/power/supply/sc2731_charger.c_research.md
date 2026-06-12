# Research: sources/linux/drivers/power/supply/sc2731_charger.c

## Purpose
`sc2731_charger.c` is a platform charger driver for the Spreadtrum SC2731 PMIC switch charger. It registers a USB charger power supply, starts/stops charging based on USB PHY charger-current notifications, and programs current, current limit, termination current, and termination voltage.

## Important APIs and Data Structures
- `struct sc2731_charger_info` stores device, parent PMIC regmap, USB PHY, notifier, USB power supply, work item, lock, charging state, register base, and current limit.
- Helpers program charger state: `sc2731_charger_start_charge()`, `sc2731_charger_stop_charge()`, `sc2731_charger_set_current_limit()`, and `sc2731_charger_set_current()`.
- Power-supply methods expose `STATUS`, `CONSTANT_CHARGE_CURRENT`, and `INPUT_CURRENT_LIMIT`, with the latter two writable while charging.
- `sc2731_charger_hw_init()` consumes battery info for termination settings, falling back to defaults when absent.

## Control Flow
- `sc2731_charger_probe()` allocates state, gets parent regmap and `reg` base, registers `sc2731_charger`, initializes hardware, obtains a USB PHY via `phys`, registers a notifier, and handles already-present chargers.
- USB notifier `sc2731_charger_usb_change()` stores the current limit and schedules work.
- `sc2731_charger_work()` starts charging when limit is nonzero and charging is false, or stops charging when limit drops to zero.
- Property get/set operations are serialized by `info->lock`.
- `sc2731_charger_remove()` unregisters the USB notifier.

## Dependencies
- Platform device, parent regmap, USB PHY notifier/current API, power_supply, mutex/workqueue, and OF.
- Compatible string is `sprd,sc2731-charger`; the node must provide `reg` and a `phys` phandle.

## Integration Points
- The companion `sc27xx_fuel_gauge.c` queries `sc2731_charger` by name for battery status.
- `power_supply_get_battery_info()` allows battery description data to tune termination current/voltage.
- USB PHY charger detection controls when charging begins and what input limit is used.

## Risks
- `platform_set_drvdata()` is not called in probe, but remove uses `platform_get_drvdata()`, so notifier unregister can dereference NULL.
- The work item is initialized with `INIT_WORK()` but not devm-cancelled in remove, creating a race with device removal.
- Current limit uses the notifier `limit` value as both input current and charge current, which may be too simple for some charger policies.
- If battery information is absent, hardcoded 120 mA and 4.35 V defaults are used.

## Test/Build Signals
- Build signal is `module_platform_driver(sc2731_charger_driver)`.
- Runtime checks should verify USB notifier registration/removal, work-driven start/stop, writable property behavior, fallback battery-info defaults, and companion fuel-gauge status lookup.
