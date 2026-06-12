# Research: sources/linux/drivers/regulator/internal.h

## Purpose
This header defines internal regulator-framework structures, logging helpers, and non-public function prototypes shared among regulator core implementation files. It is not a public driver ABI; it exposes implementation details needed by the regulator core and OF support.

## Important APIs/Data Structures
`REGULATOR_STATES_NUM` sizes per-suspend-state voltage storage. `struct regulator_voltage` stores min/max microvolt constraints. `struct regulator` represents a consumer handle, including list linkage, enable counters, bypass/device-link flags, load, deferred disables, per-state voltages, supply name, sysfs/debugfs data, and the target `struct regulator_dev`. `dev_to_rdev()` maps a `struct device` back to its regulator device.

## Control Flow
The header does not implement runtime control flow beyond inline helpers and `CONFIG_OF` stubs. Its declarations steer core get paths such as `_regulator_get_common()`, `_regulator_get()`, `_regulator_bulk_get()`, and OF lookup/parsing helpers.

## Dependencies
It includes `linux/suspend.h` for suspend-state constants and assumes public regulator headers have defined `struct regulator_dev`, `struct regulator_init_data`, `struct regulator_bulk_data`, and related types.

## Integration Points
Core files include this header to share private consumer state and lookup functions. `helpers.c` uses the internal `struct regulator` shape for `regulator_is_equal()`. OF helpers provide real functions only when `CONFIG_OF` is enabled; otherwise stubs return no device-tree data.

## Risks
Because this header exposes private structures, changes can affect multiple core files at once. The logging macros assume `rdev_get_name()` is safe. Non-OF stubs silently return no matches, which can change behavior across build configurations.

## Test/Build Signals
Compilation across `CONFIG_OF=y` and `CONFIG_OF=n` is the key signal. Additional checks should cover regulator get/bulk-get flows, suspend-state voltage storage, and code paths using `dev_to_rdev()` and internal logging macros.
