# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/dcbnl.h

## Purpose
Defines mlx5e DCBNL/DCBX configuration state and lifecycle hooks, with stubs when DCB support is disabled.

## Important APIs/Data Structures
- `struct mlx5e_cee_config` stores CEE priority group, priority-to-PG, and PFC settings.
- `struct mlx5e_dcbx` stores operational mode, CEE config, DSCP app count, TSA, buffer, cable, and rate-limit information.
- `struct mlx5e_dcbx_dp` stores data-path DSCP-to-priority and trust state.
- Hooks include `mlx5e_dcbnl_build_netdev()`, `mlx5e_dcbnl_initialize()`, app init, and app delete.

## Control Flow
No local runtime flow beyond compile-time selection. Real DCB builds use external implementations; non-DCB builds inline empty helpers.

## Dependencies
Depends on DCB and networking definitions supplied by mlx5e include context when `CONFIG_MLX5_CORE_EN_DCB` is enabled.

## Integration Points
Included by `en.h` and netdev setup paths to optionally install DCBNL operations and initialize DCB state.

## Risks
DCB structures affect traffic-class and priority behavior. In non-DCB builds, silent stubs mean callers must not rely on DCB state being present.

## Test/Build Signals
Compile both DCB and non-DCB configurations. Runtime signals include DCBNL ops availability, DSCP/PFC app handling, and correct no-op behavior when disabled.
