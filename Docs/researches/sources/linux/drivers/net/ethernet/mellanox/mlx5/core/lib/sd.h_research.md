# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.h

## Purpose
This header defines the public mlx5 Socket-Direct interface and iteration helpers for devices in a combined multi-PF group.

## Important APIs/Data Structures
`MLX5_SD_MAX_GROUP_SZ` sets the software group limit to two devices. It forward-declares `struct mlx5_sd` and declares peer lookup, channel index mapping, auxiliary-device redirection, initialization, and cleanup functions. Iteration macros walk all devices, devices up to a target, secondaries, or secondaries up to a target.

## Control Flow
Callers initialize Socket-Direct with `mlx5_sd_init` and tear it down with `mlx5_sd_cleanup`. Runtime users map a channel index to a device index and vector index or iterate peers with the macros. Auxiliary users wrap device selection with `mlx5_sd_get_adev` and `mlx5_sd_put_adev`.

## Dependencies
The header depends on mlx5 core device and auxiliary device types supplied by including contexts. The macro loops call `mlx5_sd_primary_get_peer`.

## Integration Points
`sd.c` implements the API, while core device, channel, and auxiliary-device code consume it to make combined PFs appear as one logical networking device.

## Risks
The iteration macros evaluate by repeatedly calling peer lookup; callers must use valid primary devices and be prepared for NULL when the group is absent or incomplete. Group-size assumptions are hard-coded to two.

## Test/Build Signals
Build should cover all users of the macros. Runtime tests should verify channel mapping and iteration order for primary-only, unready, and two-device combined groups.
