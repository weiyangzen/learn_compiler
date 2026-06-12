# Research: sources/linux/drivers/base/base.h

## Purpose
Defines internal driver-core data structures and declarations shared only within `drivers/base/`. It is the private glue header for buses, classes, devices, driver binding, devres, devtmpfs, device links, software nodes, pinctrl hookup, and optional auxiliary-bus initialization.

## Important APIs/data structures
- `struct subsys_private`: hidden backing object for `struct bus_type` and `struct class`, including ksets, device/driver klists, notifier chain, default parent, and glue directories.
- `struct driver_private`: internal per-driver kobject and device list linkage.
- `struct device_private`: internal per-device linkage for parent/driver/bus/class lists plus deferred-probe metadata.
- `struct devres_node`: internal managed-resource list node abstraction.
- Numerous internal declarations such as `bus_add_device()`, `bus_add_driver()`, `device_release_driver_internal()`, `driver_deferred_probe_trigger()`, device-links helpers, and optional `auxiliary_bus_init()`.

## Control flow
- This header does not execute code, but it encodes the internal layering of the driver core:
  - public bus/class/device objects point at hidden private wrappers,
  - init code in `drivers/base` calls the declared subsystem init functions,
  - feature-gated helpers compile to either real declarations or inline stubs depending on config.
- Inline helpers like `subsys_get()/subsys_put()`, `driver_match_device()`, `dev_sync_state()`, and `device_set_driver()` express common internal call patterns.

## Dependencies
- Consumed across `drivers/base/*` implementation files.
- Conditionals tie it to `CONFIG_AUXILIARY_BUS`, `CONFIG_MODULES`, `CONFIG_SYSFS`, `CONFIG_DEVTMPFS`, `CONFIG_BLOCK`, and `CONFIG_PINCTRL`.

## Integration points
- `auxiliary_bus_init()` is declared here so global driver-core initialization can include the auxiliary bus when enabled.
- Device-links, devres, and deferred-probe declarations make this header a central coupling point for many driver-core subsystems.

## Risks
- Because this is a private header for core internals, even small structure changes can ripple broadly across the driver model.
- Inline config-dependent stubs can hide missing functionality at build time; callers must understand whether a helper is compiled out.
- `device_set_driver()` documents a subtle lockless read/write requirement around `dev->driver`, which is easy to violate if internal assumptions change.

## Test/build signals
- Build success of `drivers/base` is the main signal; this header is foundational enough that breakage here is immediate and widespread.
- Config-gated declarations correspond directly to `drivers/base/Makefile` object inclusion choices and Kconfig symbols.
