# Research: sources/linux/drivers/dma/idxd/bus.c

## Purpose
This file implements the custom `dsa` bus used by the Intel IDXD subsystem. It provides driver registration helpers, device/driver type matching, probe/remove dispatch, and a modalias for userspace autoloading.

## Important APIs/data structures
- `__idxd_driver_register()` and `idxd_driver_unregister()`: exported helpers used by IDXD subdrivers.
- `dsa_bus_type`: exported `struct bus_type`.
- Matching/probe hooks: `idxd_config_bus_match`, `idxd_config_bus_probe`, `idxd_config_bus_remove`, `idxd_bus_uevent`.
- Module lifecycle: `dsa_bus_init`, `dsa_bus_exit`.
- Depends on `struct idxd_device_driver` and `struct idxd_dev` from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Control flow
- `__idxd_driver_register()` validates that the caller supplied a type list, fills the embedded `struct device_driver` with name/bus/owner metadata, and registers it against `dsa_bus_type`.
- `idxd_config_bus_match()` walks the driver’s `type[]` array until `IDXD_DEV_NONE`, matching it against the target device’s `idxd_dev->type`.
- When a match occurs, `idxd_config_bus_probe()` casts the generic driver back to `idxd_device_driver` and calls its `probe()` callback with the typed `idxd_dev`.
- Remove flow mirrors probe through `idxd_config_bus_remove()`.
- `idxd_bus_uevent()` emits `MODALIAS=idxd:t%d` so userspace can autoload matching subdrivers.
- The module init/exit handlers register and unregister the bus itself.

## Dependencies
- Linux driver core (`driver_register`, `driver_unregister`, `bus_register`, `bus_unregister`).
- Type conversion helpers and constants from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Integration points
- All IDXD subdrivers in this set, including `idxd_drv`, `idxd_dmaengine_drv`, `idxd_user_drv`, and `dsa_drv`, register through this bus layer.
- Device objects created in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c) attach to `dsa_bus_type`.

## Risks
- Matching is based entirely on static type arrays; a wrong `idxd_dev->type` or missing sentinel causes silent misbinding or out-of-bounds traversal.
- The bus modalias is generic and type-based only, so finer-grained feature matching must happen inside subdriver probe methods.

## Test/build signals
- Successful module init means `bus_register(&dsa_bus_type)` worked.
- Subdriver registration and automatic probe behavior are the runtime signals that matching and dispatch are wired correctly.
