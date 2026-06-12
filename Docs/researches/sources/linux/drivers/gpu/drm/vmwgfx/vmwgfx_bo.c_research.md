# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_bo.c

## Purpose
`vmwgfx_bo.c` implements vmwgfx buffer-object lifecycle, placement selection, pinning, cached kernel mappings, CPU synchronization ioctls, fencing, move/swap notifications, and helper links between BOs and vmwgfx resources.

## Important APIs/Data Structures
- `vmw_bo_create()` allocates and initializes a `struct vmw_bo` with TTM/GEM backing.
- Pin helpers move BOs to VRAM, start-of-VRAM, or VRAM/GMR and then pin with `ttm_bo_pin()`.
- `vmw_bo_map_and_cache_size()` and `vmw_bo_unmap()` maintain a cached `ttm_bo_kmap_obj` using `map_count`.
- `vmw_user_bo_synccpu_ioctl()` implements user CPU grab/release semantics and `cpu_writers` blocking.
- `vmw_bo_fence_single()`, `vmw_bo_move_notify()`, and `vmw_bo_swap_notify()` integrate with GPU fences and TTM movement.
- `vmw_bo_placement_set()` translates vmwgfx domain masks into ordered TTM placements.

## Control Flow
Initialization zeroes the wrapper, creates a private GEM object, sets placement, calls `ttm_bo_init_reserved()`, optionally pins, and optionally releases the reservation. Pinning reserves the BO, validates into a desired placement, pins while still reserved, and unreserves. Move notification tears down VRAM-involved cached maps and unbinds resources when a MOB backing leaves MOB placement. SyncCPU grab either waits for read fences with command submissions allowed or reserves/waits the BO and increments `cpu_writers`; release decrements the counter.

## Dependencies
The file depends on `vmwgfx_bo.h`, `vmwgfx_drv.h`, `vmwgfx_resource_priv.h`, DRM GEM helpers, TTM placement/validation/kmap/fence APIs, dma-resv, xarray, rbtrees, and vmwgfx resource and dirty-tracking helpers.

## Integration Points
Resources use BOs as guest memory MOBs and are notified on moves. Execbuf code fences BOs and releases pinned query BOs. Dumb surfaces are cleaned up from the BO destructor. User-facing GEM handles are deleted by `vmw_bo_unref_ioctl()` and looked up by `vmw_user_bo_lookup()`.

## Risks
Many operations require the BO reservation or pinning contract; violations are guarded by `dma_resv_assert_held()` or warnings but still indicate caller bugs. Cached map count balancing is critical. Destructor logic for dumb surfaces performs resource reservation and detachment under `cmdbuf_mutex`, so lock ordering must remain consistent. The source snapshot shows duplicated fragments in `vmw_bo_unpin()` and `vmw_bo_unref_ioctl()`, which should be treated as build-review signals.

## Test/Build Signals
Tests should cover each placement domain ordering, pin/unpin idempotence, start-of-VRAM placement, CPU grab/release flags, GEM handle lookup/delete, move notification from MOB to non-MOB, and map/unmap behavior across moves. Build requires TTM placement constants for custom vmwgfx memory types.
