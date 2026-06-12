# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_linecard_dev.c

## Purpose
`core_linecard_dev.c` creates auxiliary bus devices for provisioned `mlxsw` linecards and exposes a nested devlink instance for each linecard. This lets linecards report devlink info and receive firmware flash requests independently from the parent switch devlink.

## Important APIs/Data Structures
- `struct mlxsw_linecard_bdev` wraps an `auxiliary_device`, the owning `mlxsw_linecard`, and the per-device devlink private state.
- `struct mlxsw_linecard_dev` stores the linecard pointer used by devlink callbacks.
- `mlxsw_linecard_bdev_add()` and `mlxsw_linecard_bdev_del()` are called by linecard provisioning code.
- `mlxsw_linecard_driver_register()` and `mlxsw_linecard_driver_unregister()` register the auxiliary driver.
- Devlink operations forward to `mlxsw_linecard_devlink_info_get()` and `mlxsw_linecard_flash_update()`.

## Control Flow
Provisioning calls `mlxsw_linecard_bdev_add()`, which allocates an ID with `IDA`, allocates the auxiliary-device wrapper, initializes parent/release/name fields, calls `auxiliary_device_init()`, then adds the device. The auxiliary driver probe allocates a devlink instance, stores linecard private data, nests it under the parent `devlink_linecard`, and registers it. Remove unregisters and frees the nested devlink. Deletion removes and uninitializes the auxiliary device and clears `linecard->bdev`.

## Dependencies
The file depends on Linux auxiliary bus, IDA allocation, devlink, and the linecard declarations in `core.h`. It forwards behavior to `core_linecards.c` functions instead of implementing hardware register logic itself.

## Integration Points
It is the bridge between linecard provisioning state and kernel auxiliary devices. The parent device is `linecard->linecards->bus_info->dev`, and the nested devlink is attached through `devlink_linecard_nested_dl_set()`. Firmware flashing enters this file through devlink but is executed by linecard firmware code.

## Risks
The release path owns freeing the auxiliary wrapper and ID, so mismatched init/add/delete/uninit ordering could leak IDs or use freed memory. Only provisioned linecards get auxiliary devices; callers must tolerate `linecard->bdev == NULL`. Probe failures after devlink allocation must free devlink before returning, which this file handles explicitly.

## Test/Build Signals
Build requires auxiliary bus and devlink APIs. Runtime signals are auxiliary devices named with `KBUILD_MODNAME.lc`, nested devlink instances visible for provisioned linecards, working `devlink dev info`, and flash-update requests reaching the linecard flash path.
