# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.c

## Purpose
This file initializes and tears down a shared devlink instance for mlx5 PF devices based on PCI VPD serial information.

## Important APIs/Data Structures
The public APIs are `mlx5_shd_init()` and `mlx5_shd_uninit()`. It defines an empty `devlink_ops` table `mlx5_shd_ops` for the shared devlink instance. `dev->shd` stores the acquired shared devlink pointer.

## Control Flow
Initialization exits for non-PF devices. For PFs, it allocates PCI VPD data, searches for read-only keyword `V3`, falls back to PCI serial number, duplicates and trims the serial string at the first space, then calls `devlink_shd_get()` with the serial key and stores the result. Missing VPD or missing serial data is nonfatal in selected paths. Uninit calls `devlink_shd_put()` if a shared devlink exists.

## Dependencies
The file depends on PCI VPD helpers, devlink shared-device APIs, mlx5 PF detection, and devres-style cleanup annotation for `vpd_data`.

## Integration Points
Main mlx5 PF lifecycle code can call this to group related devices under a shared devlink identified by VPD serial data. `sh_devlink.h` exposes the lifecycle hooks.

## Risks
VPD parsing is hardware-data dependent; missing or malformed keywords intentionally disable shared devlink without failing init. Serial trimming at spaces may collapse distinct serial strings if firmware includes meaningful suffixes after a space. The devlink ops table is empty, so functionality depends on generic shared devlink behavior.

## Test/Build Signals
Runtime validation should cover PF versus non-PF devices, VPD with `V3`, fallback serial number, missing VPD, allocation failure, and correct `devlink_shd_put()` on uninit.
