# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ptrn.c

## Purpose
`dr_ptrn.c` manages cached hardware modify-header patterns for devices that support the pattern/argument modify-header model. It avoids programming duplicate pattern objects by comparing action templates, refcounting cached entries, allocating pattern ICM chunks, and posting pattern data to hardware.

## Important APIs/Data Structures
- Public entry points are `mlx5dr_ptrn_mgr_create()`, `mlx5dr_ptrn_mgr_destroy()`, `mlx5dr_ptrn_cache_get_pattern()`, and `mlx5dr_ptrn_cache_put_pattern()`.
- `struct mlx5dr_ptrn_mgr` owns the domain, modify-header-pattern ICM pool, cached pattern list, and `modify_hdr_mutex`.
- `struct mlx5dr_ptrn_obj` entries carry copied pattern data, ICM chunk, hardware index, action count, refcount, and list node.
- `enum dr_ptrn_modify_hdr_action_id` identifies NOP, COPY, SET, ADD, and INSERT_INLINE action encodings.

## Control Flow
The manager is created only when `mlx5dr_domain_is_support_ptrn_arg()` is true. It allocates a `DR_ICM_TYPE_MODIFY_HDR_PTRN` pool, initializes the cache list, and protects future cache operations with a mutex.

`mlx5dr_ptrn_cache_get_pattern()` locks the manager, searches for an equivalent cached pattern, and moves cache hits to the list head. Equivalence compares the full double action for COPY actions but only the low 32 bits for other actions, matching the split between pattern and runtime argument data. On a cache miss, it allocates an ICM chunk sized to the rounded action count with at least 64-byte granularity, copies the pattern, computes the hardware pattern index, masks inline data for SET/ADD/INSERT_INLINE actions, posts the pattern through `mlx5dr_send_postsend_pattern()`, and returns a refcounted object.

Release decrements the refcount under the same mutex and frees the pattern when the last user drops it. Destroy warns if the cache is still populated, frees any remaining data objects, destroys the pool, and releases the manager.

## Dependencies
The file depends on `dr_types.h`, v1 modify-header action layout definitions from `mlx5_ifc_dr_ste_v1.h`, ICM chunk allocation, domain capabilities including `hdr_modify_pattern_icm_addr`, kernel lists, mutexes, refcounts, and the send path for programming pattern memory.

## Integration Points
Modify-header action creation obtains patterns from this cache when pattern/argument mode is supported. `dr_ste.c` delegates modify-header chunk allocation to the format-specific context when pattern arguments are available, and those paths use the pattern manager to share reusable pattern templates. `dr_send.c` programs the allocated pattern chunks into hardware memory.

## Risks
Pattern comparison intentionally ignores inline data for non-COPY actions; changing hardware encoding assumptions can make the cache alias distinct patterns. Failed posts must free the newly allocated cache object without leaving it on the list. Manager destruction warns but still frees cached entries, so callers must ensure all actions have released their references before domain teardown. The computed pattern index depends on the firmware base address and `DR_ACTION_CACHE_LINE_SIZE`.

## Test/Build Signals
Build coverage should include the v1 modify-header layout macros and pattern ICM type. Runtime tests should request identical and distinct modify-header patterns, verify refcounted reuse and list promotion, exercise SET/ADD/INSERT_INLINE masking, force post-send and allocation failures, and destroy domains with an empty cache after all users put their patterns.
