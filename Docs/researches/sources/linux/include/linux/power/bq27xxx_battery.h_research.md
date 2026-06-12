# Research: sources/linux/include/linux/power/bq27xxx_battery.h

## Purpose
Declares shared structures and entry points for TI bq27xxx battery fuel-gauge support across bus-specific drivers.

## Important APIs/data structures
`enum bq27xxx_chip` enumerates supported gauge families. `struct bq27xxx_access_methods` abstracts register and bulk reads/writes. `struct bq27xxx_reg_cache` stores cached capacity and flags. `struct bq27xxx_device_info` holds device identity, options, data-memory registers, unseal key, bus methods, design limits, cache, work item, power supply, list node, mutex, and register map pointer. APIs are `bq27xxx_battery_update()`, `bq27xxx_battery_setup()`, `bq27xxx_battery_teardown()`, and `bq27xxx_battery_battery_pm_ops`.

## Control flow
Bus drivers fill `bq27xxx_device_info`, provide access callbacks, call setup to register the battery power supply and delayed work, periodically update cached readings, then call teardown on removal.

## Dependencies
Includes `linux/power_supply.h` and uses devices, delayed work, mutexes, lists, and PM ops supplied by other kernel headers.

## Integration points
Separates common fuel-gauge logic from I2C/HDQ/platform transport drivers and exposes battery properties through the power-supply class.

## Risks
Wrong chip ID or register table causes invalid gauge interpretation. Bus callbacks must obey locking and return error codes consistently. `removed` and delayed work teardown must prevent use-after-remove.

## Test/build signals
Build bus-specific bq27xxx drivers. Runtime signals include setup success, periodic property updates, suspend/resume via PM ops, and clean work cancellation on teardown.
