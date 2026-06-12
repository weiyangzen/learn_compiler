# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.h

## Purpose
This header defines the auxiliary-device representation for mlx5 SF devices and declares SF device table and driver lifecycle hooks, with no-op stubs when SF support is disabled.

## Important APIs/Data Structures
`struct mlx5_sf_dev` embeds `struct auxiliary_device` and stores parent/child mlx5 devices, BAR base address, user SF number, and hardware function ID. `struct mlx5_sf_peer_devlink_event_ctx` carries function ID, child devlink pointer, and error status through a parent notifier. It declares notifier/table create/destroy, auxiliary driver register/unregister, and `mlx5_sf_dev_allocated()`.

## Control Flow
Runtime control flow is compile-time gated. With `CONFIG_MLX5_SF`, real functions are declared. Without it, inline stubs return success, false, or no-op.

## Dependencies
It depends on `linux/auxiliary_bus.h` when SF support is enabled and on mlx5 core device definitions supplied by included driver headers in users.

## Integration Points
`sf/dev/dev.c` creates `mlx5_sf_dev` instances. `sf/dev/driver.c` consumes them during auxiliary probe/remove. `sf/devlink.c` uses the peer devlink event context through mlx5 blocking notifiers.

## Risks
Callers compiled without SF support may see successful lifecycle calls even though no SF devices can be created. The structure stores both parent and child device pointers, so ownership must remain clear: the auxiliary device lifetime owns the `mlx5_sf_dev`, while devlink/core lifetimes own the child `mlx5_core_dev`.

## Test/Build Signals
Compile both `CONFIG_MLX5_SF=y` and disabled configurations. Runtime signals are auxiliary device registration, probe/remove callbacks, and peer devlink notifier propagation.
