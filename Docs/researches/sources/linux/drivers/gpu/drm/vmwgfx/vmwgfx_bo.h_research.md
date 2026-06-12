# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_bo.h

## Purpose
`vmwgfx_bo.h` declares the vmwgfx buffer-object wrapper around TTM/GEM buffer objects, placement domains, creation parameters, pinning/mapping helpers, user-handle lookup, and priority/resource attachment utilities.

## Important APIs/Data Structures
- `enum vmw_bo_domain` maps vmwgfx placement choices to system, waitable system, VRAM, GMR, and MOB domains.
- `struct vmw_bo_params` describes allocation domain, busy fallback domain, TTM type, pinning, reservation ownership, size, optional reservation object, and scatterlist import.
- `struct vmw_bo` embeds `struct ttm_buffer_object` and adds placement arrays, cached kernel mapping, attached-resource trees, detached-resource xarray, priority counters, map/CPU-writer counters, DX query context pointer, dirty-tracking pointer, and dumb-surface association.
- Inline ref helpers wrap GEM object get/put and `to_vmw_bo()`.
- `vmw_bo_prio_add()/del()/adjust()` keep BO eviction priority aligned with attached resource priorities.

## Control Flow
Callers fill `vmw_bo_params`, create a BO with `vmw_bo_create()`, then adjust placement or pin/unpin depending on resource needs. Mapping users call `vmw_bo_map_and_cache()` and later `vmw_bo_unmap()`. User ioctls look up BOs by GEM handle through `vmw_user_bo_lookup()`. Resource code registers detached or attached resources so eviction, priority, and surface discovery can work.

## Dependencies
The header depends on SVGA register definitions, DRM TTM BO and placement APIs, Linux rbtree types, xarray, and vmwgfx forward declarations for fences, resources, surfaces, and device private state.

## Integration Points
`vmwgfx_bo.c` implements the declared operations. `vmwgfx_blit.c` uses `struct vmw_bo` for CPU copies. Contexts, cotables, surfaces, command-buffer pools, and query MOBs all use vmwgfx BOs as guest memory or device-addressable backing.

## Risks
Resource priority counters assume valid `prio` indices below `TTM_MAX_BO_PRIORITY`. `dx_query_ctx` is explicitly not refcounted and must be protected by `binding_mutex`. Cached maps are valid only while the BO is pinned or reserved and must be invalidated on moves and swapout.

## Test/Build Signals
Compile-time signals include availability of TTM/GEM headers and `TTM_MAX_BO_PRIORITY`. Tests should cover reference helpers, placement setup, map/unmap count balancing, priority changes, detached resource xarray operations, and surface lookup across dumb, detached, and attached-resource cases.
