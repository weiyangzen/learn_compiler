# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.h

## Purpose
`fs_hws_pools.h` declares flow-steering HWS pool types for packet reformat, insert-header, modify-header, and counter action sharing. It provides constants for the VLAN insert-header format supported by the bridge layer.

## Important APIs/Data Structures
- `MLX5_FS_INSERT_HDR_VLAN_ANCHOR`, `MLX5_FS_INSERT_HDR_VLAN_OFFSET`, and `MLX5_FS_INSERT_HDR_VLAN_SIZE` define the only insert-header shape accepted by `fs_hws.c`.
- `struct mlx5_fs_hws_pr` and `struct mlx5_fs_hws_pr_bulk` describe per-rule packet-reformat slots inside a bulk HWS action.
- `struct mlx5_fs_hws_pr_pool_ctx` records reformat type and encapsulation data size for PR pool creation.
- `struct mlx5_fs_hws_mh` and `struct mlx5_fs_hws_mh_bulk` describe per-rule modify-header slots inside a bulk action.
- Declared APIs cover PR/MH pool lifecycle, PR/MH acquire/release, PR action lookup, MH pattern comparison, and counter HWS action get/put.

## Control Flow
This header has no executable control flow. It defines the data path used by `fs_hws.c`: packet reformat or modify-header allocation acquires a slot from a pool, stores copied per-rule data on the slot, and later releases the slot back to the same pool.

## Dependencies
It includes Linux VLAN definitions, generic mlx5 flow-steering pools from `fs_pool.h`, and core flow definitions from `fs_core.h`. It references `enum mlx5hws_action_type`, `struct mlx5hws_action`, `struct mlx5hws_context`, `struct mlx5hws_action_mh_pattern`, counters, and mlx5 device objects.

## Integration Points
The structures are embedded in HWS action state (`fs_hws.h`) and implemented in `fs_hws_pools.c`. They connect packet reformat and modify-header resource allocation in `fs_hws.c` to HWS bulk action offsets consumed in `struct mlx5hws_rule_action`.

## Risks
Callers must preserve the pool pointer associated with each acquired slot because release validates against generic pool bitmap state. Header insertion constants are intentionally narrow; broader insert-header support requires updating validation and action construction in both header and implementation. The flexible-array bulk structures are large and must be allocated/freed through matching helpers.

## Test/Build Signals
Compilation should validate all declared types are visible to `fs_hws.c` and `fs_hws_pools.c`. Runtime signals include successful VLAN insert-header allocation, packet reformat offset assignment, modify-header pattern reuse, and balanced counter get/put calls.
