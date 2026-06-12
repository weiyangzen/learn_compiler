# Research: sources/linux/drivers/gpu/drm/qxl/qxl_object.c

## Purpose
This file implements QXL BO creation, placement, mapping, pinning, reference handling, forced deletion, surface ID checks, and global VRAM/surface eviction.

## Important APIs/data structures
- `qxl_ttm_bo_destroy()` is the TTM destroy callback that evicts surfaces, removes the BO from the GEM list, releases GEM state, and frees memory.
- `qxl_ttm_placement_from_domain()` maps QXL domains to TTM placements.
- `qxl_object_funcs` supplies GEM free/open/close, PRIME, mmap, and print callbacks.
- `qxl_bo_create()` allocates and initializes a TTM-backed `qxl_bo`.
- Mapping helpers include `qxl_bo_vmap_locked()`, `qxl_bo_pin_and_vmap()`, `qxl_bo_kmap_atomic_page()`, `qxl_bo_vunmap_locked()`, and `qxl_bo_kunmap_atomic_page()`.
- Pin, unpin, ref, unref, force-delete, and eviction helpers manage lifetime and residency.

## Control flow
BO creation initializes the GEM object, assigns object funcs, records surface metadata, derives placement from domain, initializes a reserved TTM BO, optionally pins it, then unreserves it. Mapping chooses fast I/O mappings for VRAM and surface memory or falls back to TTM vmap. Surface-domain BOs lazily allocate host surface IDs through `qxl_bo_check_id()`.

## Dependencies
The file depends on TTM, DRM GEM, iosys maps, io-mapping, QXL surface commands, PRIME helpers, and GEM lifecycle functions.

## Integration points
All allocation paths funnel through `qxl_bo_create()`. Release validation uses `qxl_bo_check_id()`. TTM move notifications call surface eviction through command helpers. GEM creation and object callbacks connect to `qxl_gem.c` and `qxl_prime.c`.

## Risks
Mapping helpers require reservation locks and assert on them. The fallback atomic mapping path increments vmap count and must be matched by unmap. Force-delete indicates leaked userspace objects and is intentionally diagnostic. Surface ID allocation is lazy, so validation paths must call `qxl_bo_check_id()` before host use.

## Test/build signals
BO allocation across CPU, VRAM, and SURFACE domains should validate and map correctly. Pin/unpin nesting, vmap map counts, surface ID allocation, and eviction under suspend or memory pressure are key runtime signals.
