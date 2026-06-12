# Research: sources/linux/drivers/dio/dio-driver.c

## Purpose
Implements the DIO driver model glue: bus matching, probing, and registration helpers used by DIO device drivers.

## Important APIs/data structures
- `dio_match_device()`: matches a `struct dio_dev` against a driver's `struct dio_device_id` table.
- `dio_device_probe()`: dispatches into a DIO driver's `probe()` callback.
- Exported APIs:
  - `dio_register_driver()`
  - `dio_unregister_driver()`
  - `dio_bus_type`
- `const struct bus_type dio_bus_type`: bus descriptor with `.match` and `.probe`.

## Control flow
Driver registration fills the embedded generic `struct device_driver` with the DIO bus pointer and driver name, then calls `driver_register()`. The driver core later invokes `dio_bus_match()` to compare a device against the driver's ID table. If matched, `dio_device_probe()` runs, optionally calling the driver's `probe()` method and storing the bound driver pointer on success.

## Dependencies
- `<linux/dio.h>` for DIO driver/device types, ID encoding rules, and conversion helpers.
- Generic driver core for `bus_register()`, `driver_register()`, and `driver_unregister()`.

## Integration points
- Consumes `struct dio_dev` objects registered by `dio.c`.
- Exposes `dio_bus_type`, which device instances use as their `dev.bus`.
- Provides the public registration API expected by out-of-file DIO drivers.

## Risks
- Matching behavior treats primary-ID-only matches and exact encoded-ID matches differently; drivers must encode IDs correctly.
- `dio_device_probe()` sets `d->driver` only after non-negative `probe()` return, so partially initialized drivers must obey the generic driver-core contract.

## Test/build signals
- Build signal: `postcore_initcall(dio_driver_init)` should register the DIO bus type before device enumeration needs it.
- Runtime signal: a DIO driver with a correct `id_table` should bind automatically to devices discovered in `dio.c`.
- Export signal: symbols `dio_register_driver`, `dio_unregister_driver`, and `dio_bus_type` are available to loadable code.
