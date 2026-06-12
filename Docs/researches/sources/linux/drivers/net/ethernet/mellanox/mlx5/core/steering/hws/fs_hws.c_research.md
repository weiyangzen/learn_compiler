# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.c

## Purpose
`fs_hws.c` bridges the mlx5 flow-steering command interface onto HWS/BWC objects for FDB steering. It creates and destroys HWS namespaces, tables, groups, rules, cached actions, packet reformat resources, and modify-header resources while delegating unsupported firmware termination tables to the existing FW command path.

## Important APIs/Data Structures
- `mlx5_flow_cmds_hws` is the exported command vector returned by `mlx5_fs_cmd_get_hws_cmds()`.
- `mlx5_fs_init_hws_actions_pool()` and `mlx5_fs_cleanup_hws_actions_pool()` manage shared actions and xarray caches in `struct mlx5_fs_hws_actions_pool`.
- `mlx5_fs_get_hws_action()` / `mlx5_fs_put_hws_action()` implement lazy, mutex-protected, refcounted creation of counter, ASO meter, and sampler HWS actions via `struct mlx5_fs_hws_data`.
- `mlx5_fs_fte_get_hws_actions()` converts an `fs_fte` action/destination description into an ordered `struct mlx5hws_rule_action` array and records per-rule resources in `fte->fs_hws_rule`.
- Packet reformat allocation uses `struct mlx5_fs_hws_pr` pool entries; modify-header allocation uses `struct mlx5_fs_hws_mh` pool entries.

## Control Flow
Namespace creation opens an HWS context with bounded queues, then initializes shared/cached actions. Flow-table creation either delegates firmware termination tables or creates an HWS FDB table, sets default miss if provided, records the hardware table ID, and creates a table destination action. Flow-group creation wraps BWC matcher creation from mask and priority. FTE creation builds HWS actions, creates a blocking BWC rule, and stores the BWC handle; delete destroys the BWC rule then releases per-rule actions; update rebuilds actions, updates the BWC rule, and either frees old resources or restores them on failure.

Action construction enforces the HWS order: decap, remove header, VLAN pop, modify header, VLAN push, delayed encap/insert, counter, tag, ASO, drop/forward destinations, destination array, last. Packet reformat allocation validates supported reformat types, acquires a PR pool slot when per-rule data is needed, copies header data, and stores an HWS-owned action reference. Modify-header allocation searches for a matching pattern pool, creates one when needed, acquires an offset, and stores copied action data.

## Dependencies
This file depends on core flow-steering structures from `fs_core.h` and `fs_cmd.h`, HWS public API declarations from `mlx5hws.h`, HWS pool helpers from `fs_hws_pools.h`, xarray for caches, firmware command fallback through `mlx5_fs_cmd_get_fw_cmds()`, counters, ASO, sampler, packet reformat, modify-header, vport, VLAN, and table objects.

## Integration Points
The file is the integration point between the higher-level flow namespace (`mlx5_flow_root_namespace`, `mlx5_flow_table`, `mlx5_flow_group`, `fs_fte`) and HWS/BWC (`mlx5hws_context`, `mlx5hws_table`, `mlx5hws_bwc_matcher`, `mlx5hws_bwc_rule`). It also exposes FW-compatible packet reformat IDs lazily through `mlx5_fs_hws_action_get_pkt_reformat_id()` for code that still needs a firmware reformat object.

## Risks
The packet reformat deallocation switch appears to fetch the L2-to-L3 tunnel pool from `el2tol2tnl_pools`, which should be reviewed because allocation uses `el2tol3tnl_pools`. Action ordering is hard-coded and must match hardware constraints. Refcounted cached actions remain allocated in xarrays until namespace cleanup, so incorrect put paths can leak HWS actions. Concurrent destination/action cache insertion relies on xarray behavior; failure handling must destroy just-created actions. Only FDB tables are supported, and unsupported action masks or reformat forms return errors.

## Test/Build Signals
Build signals include compiling with `CONFIG_MLX5_HW_STEERING` and all flow command callbacks. Runtime signals include namespace open/close, FDB table create/modify/destroy, group create/destroy, FTE create/delete/update with counters, VLAN, modify-header, packet reformat, ASO meter, sampler, multi-destination arrays, and firmware termination-table fallback. Error-path tests should cover unsupported namespaces, unsupported reformat parameters, action overflow, update rollback, and cached action refcount release.
