# Research: sources/linux/drivers/gpu/drm/drm_gem_vram_helper.c

## Purpose

This file implements GEM VRAM helpers for simple DRM devices with dedicated video memory. It builds a TTM-backed VRAM memory manager, creates GEM objects that can live in VRAM or system memory, provides pinning and vmap helpers, implements dumb-buffer creation, pins scanout buffers during plane prepare, exposes VRAM debugfs state, and validates display modes against available VRAM.

## Important APIs/Data Structures

- `struct drm_gem_vram_object` embeds a TTM buffer object, placement arrays, vmap cache state, and vmap use count.
- `struct drm_vram_mm` stores VRAM base, size, and the TTM device used for VRAM allocations.
- `drm_gem_vram_create()` creates a GEM VRAM object and initializes its TTM BO.
- `drm_gem_vram_put()` releases the TTM BO reference and triggers GEM cleanup through TTM destruction.
- `drm_gem_vram_offset()` returns the byte offset of a pinned object in VRAM.
- `drm_gem_vram_vmap()` and `drm_gem_vram_vunmap()` map/unmap object memory in kernel address space with delayed actual unmap.
- Dumb-buffer helpers include `drm_gem_vram_fill_create_dumb()` and `drm_gem_vram_driver_dumb_create()`.
- Plane helpers include `drm_gem_vram_plane_helper_prepare_fb()` and `drm_gem_vram_plane_helper_cleanup_fb()`.
- VRAM manager helpers include `drmm_vram_helper_init()`, `drm_vram_mm_debugfs_init()`, and `drm_vram_helper_mode_valid()`.

## Control Flow

- `drm_gem_vram_create()` requires `dev->vram_mm`, allocates a driver-specific or default object, installs default funcs, initializes GEM shmem state, sets initial placement to system memory, and calls `ttm_bo_init_validate()`.
- Placement construction in `drm_gem_vram_placement()` builds a TTM placement list from VRAM/system/topdown flags.
- Pinning reserves the TTM BO, optionally updates placement, validates into the requested memory domain, and increments TTM pin count. Unpinning reserves and calls `ttm_bo_unpin()`.
- `drm_gem_vram_offset()` requires an existing TTM pin and returns the resource start page shifted to bytes.
- vmap requires the GEM reservation lock, reuses an existing cached map if available, otherwise calls `ttm_bo_vmap()`. vunmap decrements the use count but delays `ttm_bo_vunmap()` until a later move/delete notification.
- Dumb-buffer creation computes aligned pitch and page-rounded size, creates a VRAM object, publishes a GEM handle, fills ioctl return fields, and drops the allocation reference.
- Plane prepare pins every framebuffer GEM object to VRAM before calling `drm_gem_plane_helper_prepare_fb()` for fence setup. Cleanup unpins all old framebuffer objects.
- TTM device callbacks handle TT creation/destruction, eviction placement, move notifications, memory moves, and I/O memory bus reservation for VRAM resources.
- `drmm_vram_helper_init()` allocates `dev->vram_mm`, initializes TTM and the VRAM range manager, and registers a managed cleanup action.
- Mode validation estimates a 32-bit framebuffer size and rejects modes whose framebuffer would consume more than half of VRAM.

## Dependencies

- TTM provides buffer-object initialization, reservation, validation, pinning, moves, vmap, memory resource managers, and TT lifecycle.
- DRM GEM core provides object initialization, handle creation, mmap offsets, object funcs, and managed cleanup.
- GEM TTM helpers provide default mmap and debug printing for VRAM objects.
- GEM framebuffer and atomic helpers provide framebuffer object lookup and implicit-fence prepare behavior.
- DRM debugfs exposes VRAM memory-manager state.

## Integration Points

- Drivers initialize the subsystem with `drmm_vram_helper_init()` and store the manager in `drm_device.vram_mm`.
- Drivers can use `drm_gem_vram_driver_dumb_create()` as `dumb_create`, and use the VRAM plane prepare/cleanup helpers for scanout buffers.
- Hardware programming paths call `drm_gem_vram_offset()` after prepare/pin to obtain the VRAM address for scanout, cursor, or blit engines.
- Debugfs registration adds a `vram-mm` file showing TTM resource-manager state.
- Display mode validation can call `drm_vram_helper_mode_valid()` from mode-config hooks.

## Risks

- Scanout requires objects pinned in VRAM. Calling `drm_gem_vram_offset()` without a pin returns an error and indicates an invalid hardware-programming sequence.
- vmap caching delays actual unmap until eviction or delete notification; move notification warns if a live vmap use count remains.
- The TTM move callback has a multihop path for BOs without an existing resource and non-system destination; incorrect TTM expectations can break first placement.
- Plane prepare must unwind any already pinned planes when a later pin or fence preparation fails.
- Mode validation is conservative and assumes 32-bit pixels and half of VRAM; it does not account for current fragmentation or already pinned buffers.
- The helper is intended for simple dedicated-VRAM devices; more complex memory policies may need driver-specific TTM integration.

## Test/Build Signals

- Build signal: VRAM-helper drivers link TTM callbacks, GEM object funcs, dumb-create helpers, debugfs init, and plane helpers.
- Initialization signal: `drmm_vram_helper_init()` should create a TTM device and VRAM range manager and clean them up through DRM managed actions.
- Dumb-buffer signal: create/map/mmap paths should allocate GEM VRAM objects, create handles, and expose valid VMA offsets.
- Plane signal: atomic commits should pin framebuffer BOs to VRAM during prepare and unpin them during cleanup.
- Debug signal: `vram-mm` debugfs output should reflect the VRAM range manager state and allocations.
- Mode signal: modes whose estimated framebuffer exceeds half of VRAM should return `MODE_MEM`; smaller modes should return `MODE_OK`.
