# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.c

## Purpose
Implements a generic mlx5 mapping service that assigns small integer IDs to opaque fixed-size data blobs. It supports shared contexts, refcounted mappings, RCU lookups, and optional delayed ID removal to avoid hardware/software reuse races.

## Important APIs/Data Structures
`struct mapping_ctx` owns an xarray from id to item, a hash table from data to item, a mutex, optional delayed-work pending list, identity fields for shared contexts, and a refcount. `struct mapping_item` stores id, data, use count, hash/list nodes, RCU head, and timeout. Public APIs are `mapping_add()`, `mapping_remove()`, `mapping_find()`, `mapping_create()`, `mapping_create_for_id()`, and `mapping_destroy()`.

## Control Flow
`mapping_add()` hashes the data, reuses an existing identical item if present, otherwise allocates an item and ID via `xa_alloc()`. `mapping_remove()` decrements the item count; the final release removes it from the hash and either frees immediately or moves it to a delayed pending list. Delayed work expires pending items after `MAPPING_GRACE_PERIOD`. `mapping_find()` performs an RCU xarray lookup and copies data to the caller.

## Dependencies
Uses Linux `jhash`, xarray, hashtable, refcount, mutex, spinlock, delayed work, and RCU primitives. It includes only `mapping.h` plus kernel support headers.

## Integration Points
`rep/tc.c` receives CQE metadata and uses mapping contexts such as `esw->offloads.reg_c0_obj_pool` to restore TC metadata to skbs. Other mlx5 TC objects can share a context with `mapping_create_for_id()`.

## Risks
Correctness relies on matching `mapping_remove()` calls to every successful `mapping_add()`. Delayed removal protects against fast ID reuse but extends memory lifetime and requires destroy to flush pending work. `mapping_destroy()` assumes no live users remain after the shared-context refcount reaches zero.

## Test/Build Signals
Useful checks include duplicate add/remove refcount behavior, `mapping_find()` after immediate and delayed removal, and shared-context create/destroy reference handling. Build failures surface as xarray/refcount API mismatches.
