# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/rl.c

## Purpose
This file provides two related services: generic firmware scheduling-element commands and packet-pacing rate-limit table management. It lets callers create/modify/destroy scheduling hierarchy elements and share or dedicate hardware rate-limit entries.

## Important APIs/Data Structures
Scheduling APIs include `mlx5_qos_tsar_type_supported()`, `mlx5_qos_element_type_supported()`, `mlx5_create_scheduling_element_cmd()`, `mlx5_modify_scheduling_element_cmd()`, and `mlx5_destroy_scheduling_element_cmd()`. Rate-limit APIs include `mlx5_rl_is_in_range()`, `mlx5_rl_are_equal()`, `mlx5_rl_add_rate_raw()`, `mlx5_rl_remove_rate_raw()`, `mlx5_rl_add_rate()`, `mlx5_rl_remove_rate()`, `mlx5_init_rl_table()`, and `mlx5_cleanup_rl_table()`. `struct mlx5_rl_table` stores max size/range, lock, refcount, and entries; `struct mlx5_rl_entry` stores firmware index, refcount, raw rate-limit context, UID, and dedicated/shared mode.

## Control Flow
Scheduling commands fill firmware command buffers with hierarchy, element ID, modify bitmask, and scheduling context. Rate-limit initialization reads packet-pacing capabilities and reserves hardware index zero as unlimited. Add-rate validates range, lazily allocates the entry array, finds an identical reusable entry or free slot, programs `SET_PP_RATE_LIMIT` if new, increments references, and returns the hardware index. Remove-rate finds the entry, decrements references, clears hardware when the last user leaves, and frees the lazy table when the table refcount drops to zero. Cleanup clears any configured entries before freeing memory.

## Dependencies
The file depends on mlx5 command execution, QoS capability macros, firmware scheduling and packet-pacing command layouts, mutex/lockdep helpers, and exported mlx5 core symbols.

## Integration Points
`qos.c` uses the scheduling command helpers for NIC QoS nodes. Packet pacing users such as queue, RDMA, or traffic-control paths use the rate-limit table to program reusable hardware rates.

## Risks
Table refcounting and entry refcounting are separate and must stay balanced. Dedicated entries intentionally skip deduplication, which can exhaust limited hardware slots. `mlx5_rl_remove_rate_raw()` assumes a valid nonzero index and active table. Range values are firmware units, so user-facing conversions must be handled by callers.

## Test/Build Signals
Build checks exported symbols. Runtime validation should cover unsupported packet pacing, min/max rate rejection, duplicate shared rates, dedicated allocation, table-full failures, raw and structured remove paths, and cleanup with live entries.
