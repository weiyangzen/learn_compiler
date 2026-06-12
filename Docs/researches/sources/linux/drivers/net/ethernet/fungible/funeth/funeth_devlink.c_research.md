# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_devlink.c

## Purpose
Provides thin devlink allocation, registration, unregistration, and free wrappers for the Fungible Ethernet driver.

## Important APIs/Data Structures
- `fun_dl_ops` is an empty `struct devlink_ops` table for the driver.
- `fun_devlink_alloc()` allocates a devlink instance with private storage sized as `struct fun_ethdev`.
- `fun_devlink_register()`, `fun_devlink_unregister()`, and `fun_devlink_free()` wrap the corresponding devlink core calls.

## Control Flow
The Ethernet probe path is expected to call `fun_devlink_alloc()` before initializing `struct fun_ethdev` private state, register the devlink once ready, unregister it during teardown, and then free it after users can no longer access the instance.

## Dependencies
Includes `funeth.h` for `struct fun_ethdev` and `funeth_devlink.h` for wrapper declarations. Relies on the Linux devlink core selected by `FUN_ETH`.

## Integration Points
This file is linked into `funeth.o` by `funeth/Makefile`. The devlink private area acts as the allocation home for `struct fun_ethdev`, whose embedded `struct fun_dev` is used by the common core services.

## Risks
The devlink ops table is currently empty, so no driver-specific devlink commands, params, health reporters, or reload operations are exposed here. Lifetime ordering is important: unregister must precede free, and netdev/devlink-port users must not outlive the devlink private state.

## Test/Build Signals
Build should confirm devlink APIs and wrapper prototypes match. Runtime signals include successful devlink instance allocation, registration visible through devlink tooling, clean unregister/free during remove, and absence of use-after-free warnings under repeated probe/remove.
