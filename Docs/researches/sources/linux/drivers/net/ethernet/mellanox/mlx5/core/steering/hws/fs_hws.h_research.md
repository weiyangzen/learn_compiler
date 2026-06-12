# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.h

## Purpose
`fs_hws.h` defines the flow-steering-side storage used to attach HWS objects to mlx5 flow namespace, table, group, action, and rule structures. It also declares the HWS flow command accessor and capability helpers, with stubs when hardware steering is not configured.

## Important APIs/Data Structures
- `struct mlx5_fs_hws_actions_pool` groups shared actions, packet-reformat pools, modify-header pools, and xarray caches for table, vport, ASO meter, sampler, and destination actions.
- `struct mlx5_fs_hws_context` wraps the HWS context and action pool for a root namespace.
- `struct mlx5_fs_hws_table`, `struct mlx5_fs_hws_matcher`, and `struct mlx5_fs_hws_rule` store HWS table, BWC matcher, BWC rule, and per-rule action bookkeeping.
- `struct mlx5_fs_hws_action` stores an HWS action plus associated pool data, firmware reformat ID cache, and a mutex for lazy FW reformat allocation.
- `struct mlx5_fs_hws_data` is the refcounted lazy-action holder used for counters, ASO meters, and samplers.
- Declared APIs include `mlx5_fs_get_hws_action()`, `mlx5_fs_put_hws_action()`, `mlx5_fs_hws_action_get_pkt_reformat_id()`, `mlx5_fs_hws_is_supported()`, and `mlx5_fs_cmd_get_hws_cmds()`.

## Control Flow
This header is mostly declarative. Configuration flow is expressed through the `#ifdef CONFIG_MLX5_HW_STEERING` block: full functions are available when enabled; otherwise capability checks return false, command lookup returns NULL, and packet-reformat ID conversion returns `-EOPNOTSUPP`.

## Dependencies
It includes the public HWS API (`mlx5hws.h`) and HWS flow-steering pools (`fs_hws_pools.h`). The structures reference mlx5 flow resources such as `mlx5_fc`, `mlx5_exe_aso`, packet reformat objects, mutexes, refcounts, and xarrays.

## Integration Points
These structs are embedded or referenced by core flow-steering objects so `fs_hws.c` can store HWS state directly on namespace/table/group/FTE/action objects. Pool and action fields connect to `fs_hws_pools.c`, BWC entry points in `mlx5hws.h`, and firmware fallback paths.

## Risks
The data structures contain ownership-sensitive pointers: per-rule action arrays must be freed in reverse dependency order, PR/MH pool slots must be released to their original pools, and cached action refcounts must be balanced. The `CONFIG_MLX5_HW_STEERING` guard means callers must tolerate NULL command tables and `-EOPNOTSUPP` stubs.

## Test/Build Signals
Compile both with and without `CONFIG_MLX5_HW_STEERING` to verify real declarations and stubs. Runtime coverage should demonstrate that flow objects retain HWS state across create, update, and delete, and that lazy packet reformat ID allocation is serialized by the embedded mutex.
