# Research: sources/linux/drivers/gpu/drm/xe/xe_mem_pool.h

## Purpose
`xe_mem_pool.h` declares the public API for Xe BO-backed DRM MM suballocation pools.

## Important APIs/Data Structures
The header declares `struct xe_mem_pool` as opaque, includes `xe_mem_pool_types.h` for node types, and exposes initialization, shadow sync/swap, address accessors, swap-guard retrieval, iomem flush/readback, node allocation/insertion/free, node CPU address lookup, and debug dump functions.

## Control Flow
Callers create a pool with `xe_mem_pool_init()`, allocate a `xe_mem_pool_node`, insert it into the pool with a byte size, use the returned CPU/GPU offsets through helpers, flush or sync if needed, and free the node when done. Shadow users retrieve the mutex and call locked helpers.

## Dependencies
The header includes Linux sizes/types and DRM MM, and forward-declares `struct drm_printer`, `struct xe_mem_pool`, and `struct xe_tile`.

## Integration Points
The API is intended for Xe modules that need many small GPU-visible allocations within one pinned BO. Debug code can dump allocator state through a DRM printer.

## Risks
The header does not encode lock requirements in the type system; callers must obey `_locked` function contracts. `xe_mem_pool_insert_node()` takes a `u32 size`, so oversized allocations outside that range are not represented.

## Test/Build Signals
Build success requires consumers to include the types header and DRM MM. Runtime tests should cover normal allocation/free, guard-space exclusion, iomem flush/sync, and shadow swap behavior.
