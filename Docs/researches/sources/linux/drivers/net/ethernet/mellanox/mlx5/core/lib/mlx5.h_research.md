# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/mlx5.h

## Purpose
This internal mlx5 library header collects declarations for shared mlx5 helper subsystems and provides small inline helpers for uplink netdev references and Socket-Direct state access.

## Important APIs/Data Structures
It declares reserved GID helpers, core dump helpers, and `struct mlx5_sd`. The inline `mlx5_uplink_netdev_get` takes the uplink-netdev mutex, grabs a netdev reference with the mlx5 tracker, and returns the current uplink. `mlx5_uplink_netdev_put` releases that reference. `mlx5_get_sd` and `mlx5_set_sd` read and write the `dev->sd` Socket-Direct pointer.

## Control Flow
There is no standalone control flow beyond inline locking and reference management. Uplink users call get, operate on the netdev under a reference, then call put. Socket-Direct initialization code stores an allocated `struct mlx5_sd` through `mlx5_set_sd`, and other users fetch it through `mlx5_get_sd`.

## Dependencies
The header includes `mlx5_core.h`, so it depends on the full core device type and logging/command declarations. It also depends on netdevice reference APIs and the `mlx5e_res` fields embedded in `struct mlx5_core_dev`.

## Integration Points
`sd.c` uses the Socket-Direct accessors. Network-facing code uses the uplink helpers around notifier replay and netdev access. Core dump and reserved GID declarations are implemented elsewhere but exported through this common header.

## Risks
`mlx5_uplink_netdev_get` calls `netdev_hold` on whatever pointer is stored; callers rely on initialization and lifetime rules that ensure the pointer is valid. The helpers hide the locking boundary, so callers must not assume the returned pointer remains the current uplink after the mutex is released.

## Test/Build Signals
Build validation should cover users with `CONFIG_MLX5_CORE_EN` and Socket-Direct support. Runtime checks should exercise uplink replacement while consumers get/put references and Socket-Direct init/cleanup storing and clearing `dev->sd`.
