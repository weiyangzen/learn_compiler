# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.c

## Purpose
`fs_hws_pools.c` implements flow-steering pools for HWS packet-reformat and modify-header bulk actions, plus HWS action helpers for flow counters. It lets many flow rules share one bulk HWS action while each rule receives a unique offset/data slot.

## Important APIs/Data Structures
- PR pool creation allocates `struct mlx5_fs_hws_pr_bulk`, initializes a `mlx5_fs_bulk`, fills per-offset `struct mlx5_fs_hws_pr` records, and creates a bulk HWS reformat/insert-header action.
- MH pool creation allocates `struct mlx5_fs_hws_mh_bulk`, initializes per-offset `struct mlx5_fs_hws_mh` records, and creates a bulk modify-header HWS action for one pattern.
- `mlx5_hws_pool_update_threshold()` scales pool threshold from used units with a maximum cap.
- Public functions include PR/MH pool init, cleanup, acquire, release, action lookup, pattern matching, and `mlx5_fc_get_hws_action()` / `mlx5_fc_put_hws_action()`.

## Control Flow
Packet-reformat bulk creation first verifies the FDB root namespace is in HMFS mode and has an HWS context, then creates an HWS reformat or insert-header action based on the pool context. Acquire delegates to `mlx5_fs_pool_acquire_index()` and maps the returned bulk/index to a PR or MH entry. Release maps the entry back to a pool index and warns if it was not acquired. Bulk destroy refuses to free while any slot is still in use, destroys the bulk HWS action, cleans the bitmap, and frees memory.

Modify-header pools duplicate the pattern at init, compare future patterns by size and action words, and allocate a bulk HWS modify-header action when a new bulk is needed. Counter helpers take a local counter reference, lazily create or reference a bulk counter HWS action via `mlx5_fs_get_hws_action()`, and drop both HWS and local counter references on put.

## Dependencies
The implementation depends on `fs_pool.h` generic pool/bulk helpers, `fs_core.h`, HWS action creation APIs from `mlx5hws.h`, FDB root namespace lookup, HMFS mode checks, mlx5 counter bulk state, xarray-managed contexts from `fs_hws.c`, VLAN/Ethernet sizes, and kernel allocation/refcount helpers.

## Integration Points
`fs_hws.c` initializes these pools in the namespace action pool, uses PR entries for packet reformat actions, MH entries for modify-header actions, and counter helpers while translating FTE actions. Pool destroy is invoked during namespace cleanup or when dynamically created PR/MH pools are removed.

## Risks
Bulk length is fixed at 65536, so memory consumption can be high for each distinct reformat size or modify-header pattern. Destroy returns `-EBUSY` if any slot remains allocated, making balanced release critical. Pattern comparison treats action data as big-endian words and only matches exact pattern sizes. Namespace/mode lookups can fail if HWS context is unavailable. Counter helper failure must undo the local counter reference.

## Test/Build Signals
Tests should exercise PR pool init for L3-to-L2, L2-to-L3 tunnel, L2-to-L2 tunnel, and insert-header types; MH pool reuse for identical patterns; acquire/release balance; destroy while busy; counter HWS action get/put refcounting; and namespace cleanup with no leaked pool entries.
