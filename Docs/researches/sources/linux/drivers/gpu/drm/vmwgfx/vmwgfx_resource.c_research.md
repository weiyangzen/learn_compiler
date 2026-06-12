# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_resource.c

## Purpose
Implements the generic vmwgfx resource lifecycle: reference counting, ID allocation, reservation, validation, guest-memory binding, eviction, pinning, dirty cleanup, and lookup from user handles.

## Important APIs/data structures
Core APIs include `vmw_resource_init()`, `vmw_resource_alloc_id()`, `vmw_resource_release_id()`, `vmw_resource_reserve()`, `vmw_resource_unreserve()`, `vmw_resource_validate()`, `vmw_resource_pin()`, `vmw_resource_unpin()`, `vmw_resource_mob_attach()`, `vmw_resource_mob_detach()`, `vmw_resource_unbind_list()`, `vmw_resource_evict_all()`, `vmw_resource_clean()`, and `vmw_resources_clean()`. It operates through `struct vmw_resource` and the `vmw_res_func` vtable.

## Control flow
Initialization attaches a resource to a type-specific manager and optionally delays hardware ID allocation. Validation reserves the resource, allocates or validates backup BO storage when required, creates hardware state, binds guest memory, moves the resource to LRU tracking, and handles dirty upload. Eviction reserves candidates, unbinds or destroys them through type callbacks, and frees device IDs. Pinning validates and increments pin counts; unpinning decrements and re-enables eviction.

## Dependencies
Depends on TTM placement and validation, vmwgfx binding/BO/driver/private resource headers, ID allocators, resource managers, dma-resv locking, fences, and type-specific callback tables.

## Integration points
All vmwgfx resource types use this file as the common lifecycle engine, including surfaces, contexts, shaders, views, cotables, and simple resources. Dirty-page tracking in `vmwgfx_page_dirty.c` calls into `vmw_resource_dirty_update()` and `vmw_resources_clean()`.

## Risks
Reservation and validation paths are concurrency-sensitive and rely on exact pairing of reserve/unreserve, backup BO references, and MOB attach/detach. Eviction loops can retry repeatedly and log after `VMW_RES_EVICT_ERR_COUNT`; type callbacks must be correct or common cleanup can leak hardware state.

## Test/build signals
Build coverage is broad across vmwgfx resource types. Runtime signals include successful resource creation/destruction ioctls, eviction under memory pressure, suspend/resume cleanup, dirty synchronization, and no warnings from reservation or LRU invariants.
