# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.h

## Purpose
Defines the MPESW LAG interface and state containers used by mlx5 LAG and eswitch code. It also hides MPESW event hooks behind eswitch configuration guards.

## Important APIs/Data Structures
`struct lag_mpesw` stores MPESW work state and per-port PF metadata IDs. `enum mpesw_op` describes enable and disable operations. `struct mlx5_mpesw_work_st` carries a work item, target LAG pointer, operation, completion, and result code. Declared APIs include MPESW enable/disable, mode query, mirred validation, direct LAG disable, speed update work, and port-change notifier handling.

## Control Flow
The header provides declarations when `CONFIG_MLX5_ESWITCH` is enabled and inline no-op fallbacks for eswitch-only hooks otherwise. The always-declared enable/disable/query/mirred functions are implemented in `mpesw.c` for builds that include the object.

## Dependencies
Includes `lag.h` and `mlx5_core.h`, and its function signatures reference netdevice, notifier, workqueue, completion, and netlink extack types through included kernel headers in users. The MPESW state assumes `MLX5_MAX_PORTS` from mlx5 LAG definitions.

## Integration Points
Used by the LAG core to embed MPESW state in `struct mlx5_lag`, queue mode changes, update speeds after port events, and expose MPESW mode status to other mlx5 components. TC offload paths use the mirred helper to reject unsupported forwarding.

## Risks
Fallback stubs can make MPESW-related call sites compile in non-eswitch builds while doing nothing. The work-state structure is stack/heap-owned by callers in `mpesw.c`, so users must not retain it after completion. `lag_mpesw.mpesw_work` is declared but most active enable/disable work is carried by `mlx5_mpesw_work_st`, which can be confusing during maintenance.

## Test/Build Signals
Build with eswitch enabled to require the notifier/work declarations, and without it to validate no-op stubs. Runtime behavior is mostly validated through `mpesw.c`: MPESW mode query, speed-update work, and port-change notifier paths.
