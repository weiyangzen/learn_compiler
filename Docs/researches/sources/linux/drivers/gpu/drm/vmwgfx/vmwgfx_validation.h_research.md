# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_validation.h

## Purpose
This header declares the vmwgfx validation context API used around command submission. It defines the shared context structure, dirty-state constants, initialization macro, inline BO reservation/fencing helpers, memory alignment, and exported validation functions.

## Important APIs/data structures
`struct vmw_validation_context` contains resource lists, a BO list, allocator page list, TTM ww acquire ticket, optional resource mutex, duplicate-merge flag, allocator state, and optional software context hash table access. `DECLARE_VAL_CONTEXT()` creates an initialized stack context. Dirty flags are `VMW_RES_DIRTY_NONE`, `VMW_RES_DIRTY_SET`, and `VMW_RES_DIRTY_CLEAR`. Inline helpers expose `vmw_validation_has_bos()`, `vmw_validation_bo_reserve()`, `vmw_validation_bo_fence()`, and `vmw_validation_align()`.

## Control flow
Users declare a context, add resources/BOs, call `vmw_validation_prepare()`, submit commands, then call `vmw_validation_done()` on success or `vmw_validation_revert()` on failure. Lower-level APIs allow explicit reserve, validate, unreserve, hash drop, memory preload, dirty-state updates, and backup-buffer switching.

## Dependencies
The header depends on Linux list/hash/ww mutex definitions and TTM execbuf utility types. It forward-declares vmwgfx BO/resource/fence structures to avoid pulling in full implementation headers.

## Integration points
This API is used by execbuf, KMS dirty/update paths, resource validation, GB surface coherent tracking, and any command path that needs to reserve a set of resources plus their backup BOs.

## Risks
Callers must pair prepare with done or revert; otherwise resources and BOs can stay reserved or referenced. The context allocator memory is reclaimed only by cleanup APIs. Duplicate merging behavior changes first-use and dirty tracking semantics, so callers must not assume every `add_resource()` creates a fresh node.

## Test/build signals
Build signals are compile coverage across vmwgfx files including this header. Runtime signals include command submission success/failure paths, interruptible reservation tests, duplicate resource validation, and dirty state propagation.
