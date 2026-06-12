# Research: sources/linux/drivers/gpu/drm/xe/xe_mem_pool_types.h

## Purpose
`xe_mem_pool_types.h` defines the small public types and flags used by the Xe memory pool API.

## Important APIs/Data Structures
`XE_MEM_POOL_BO_FLAG_INIT_SHADOW_COPY` requests creation of a shadow BO during pool initialization. `struct xe_mem_pool_node` wraps a `struct drm_mm_node` for sub-range allocations.

## Control Flow
Clients allocate a `struct xe_mem_pool_node`, insert its `sa_node` into a pool through `xe_mem_pool_insert_node()`, and later remove/free it through `xe_mem_pool_free_node()`. The flag is consumed by `xe_mem_pool_init()` to initialize shadow support.

## Dependencies
The header includes `<drm/drm_mm.h>` for `struct drm_mm_node`.

## Integration Points
`xe_mem_pool.h` includes this header so consumers can allocate nodes without seeing the private `struct xe_mem_pool`.

## Risks
The node contains only allocator metadata; ownership and pool association are implicit through `sa_node.mm` after insertion. Uninserted nodes cannot be used with helpers that recover the pool.

## Test/Build Signals
Compile-time use is straightforward. Runtime signals come from successful node insertion/removal and correct behavior when shadow-copy initialization is requested.
