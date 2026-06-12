# Research: sources/linux/drivers/staging/greybus/gbphy.h

## Purpose
`gbphy.h` is the internal API for drivers that bind to Greybus Bridged-Phy child devices. It defines gbphy device/driver types, match ids, registration helpers, and runtime PM wrappers.

## Important APIs/Data Structures
- `struct gbphy_device` stores id, CPort descriptor, parent bundle, list node, and embedded `struct device`.
- `struct gbphy_device_id` matches on a Greybus protocol id.
- `struct gbphy_driver` wraps probe/remove callbacks, id table, and `struct device_driver`.
- `GBPHY_PROTOCOL()` initializes match-table entries.
- `module_gbphy_driver()` registers module init/exit through gbphy helpers.
- Runtime PM helpers wrap `pm_runtime_*` when `CONFIG_PM` is enabled and become no-ops otherwise.

## Control Flow
The header has inline control flow only. `gbphy_runtime_get_sync()` gets a runtime PM reference and undoes it on error. `gbphy_runtime_put_autosuspend()` marks last busy and autosuspends. No-PM builds return success and no-op.

## Dependencies
It depends on Greybus core types, Linux device driver types, module macros, PM runtime APIs, and container macros provided by the surrounding kernel headers.

## Integration Points
- Implemented by `gbphy.c`.
- Used by bridged-phy protocol drivers in this file set: `gpio.c`, `i2c.c`, and `pwm.c`.
- `gb_gbphy_get_data()` and `gb_gbphy_set_data()` provide per-device driver data storage.

## Risks
- Runtime PM wrappers hide PM differences across configs; drivers must still pair get/put calls correctly.
- `to_gbphy_dev()` and `to_gbphy_driver()` rely on embedded object layout and must only be used with matching device/driver instances.
- Match tables are terminated by a zero `protocol_id`, so protocol id zero cannot be matched.

## Test/Build Signals
- Compile tests should include both `CONFIG_PM=y` and no-PM configurations.
- Driver registration tests should verify `module_gbphy_driver()` expands correctly and gbphy child drivers bind by protocol id.
