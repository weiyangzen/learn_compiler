# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/rdma.h

## Purpose
This header exposes the mlx5 core RoCE enable/disable hooks while compiling them out as no-op stubs when eswitch support is absent.

## Important APIs/Data Structures
When `CONFIG_MLX5_ESWITCH` is enabled it declares `mlx5_rdma_enable_roce()` and `mlx5_rdma_disable_roce()`. Otherwise it provides inline stubs returning success or doing nothing. There are no local structs.

## Control Flow
The only control flow is compile-time: the active implementation is selected by `CONFIG_MLX5_ESWITCH`.

## Dependencies
The header depends on `mlx5_core.h` for `struct mlx5_core_dev` and on the build configuration for feature gating.

## Integration Points
Core lifecycle code can call the RoCE hooks unconditionally without adding its own eswitch ifdefs. This keeps feature-gating localized to the header.

## Risks
When eswitch support is disabled, callers see successful RoCE enable even though no hardware programming occurs. That is intentional but requires users to understand the configuration-dependent behavior.

## Test/Build Signals
Compilation under both eswitch and non-eswitch configurations is the main signal. Runtime behavior is validated through `rdma.c` only when the implementation is compiled in.
