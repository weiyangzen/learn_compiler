# Research: sources/linux/drivers/gpu/drm/drm_fbdev_shmem.c

## Purpose
This file provides fbdev emulation for DRM devices backed by GEM SHMEM objects. It creates a dumb SHMEM client buffer, maps it into CPU address space, wires fbdev deferred-I/O operations to DRM damage reporting, and exposes fbdev mmap through page-based deferred I/O.

## Important APIs/Data Structures
- `drm_fbdev_shmem_driver_fbdev_probe()` is the exported probe entry point for `struct drm_driver.fbdev_probe`.
- `drm_fbdev_shmem_fb_ops` combines generated deferred sysmem read/write/draw operations with DRM fb helper default ops.
- `drm_fbdev_shmem_get_page()` supplies page references from `struct drm_gem_shmem_object.pages` for deferred-I/O mmap tracking.
- `drm_fbdev_shmem_helper_funcs.fb_dirty` calls the DRM framebuffer `dirty` callback for accumulated damage.
- Key structures are `struct drm_gem_shmem_object`, `struct drm_client_buffer`, `struct drm_fb_helper`, `struct fb_info`, and `struct fb_deferred_io`.

## Control Flow
Probe logs requested surface dimensions, converts bpp/depth into a legacy DRM format, creates a dumb client buffer, casts the GEM object to SHMEM, and vmaps the buffer. I/O memory mappings are rejected because this helper expects ordinary system memory. It then stores helper state, fills `fb_info`, sets fb_ops and screen metadata, configures deferred I/O with a short delay and `get_page`, and initializes fb deferred I/O.

On mmap, the helper marks the VMA write-combined if the SHMEM object uses `map_wc`, then delegates to `fb_deferred_io_mmap()`. Dirty handling ignores empty clips and otherwise forwards a single clip to `fb->funcs->dirty()`. Destroy tears down deferred I/O, finalizes the fb helper, vunmaps and deletes the client buffer, and releases the DRM client.

## Dependencies
This file depends on DRM fb helper core, GEM framebuffer helper object lookup, GEM SHMEM helper internals, DRM client buffer allocation and vmap, Linux fbdev deferred I/O, and generated fbdev sysmem operation macros. It assumes the active vmap keeps SHMEM pages available while deferred I/O resolves page references.

## Integration Points
SHMEM-based DRM drivers can use this file as their fbdev emulation backend. It integrates with generic fb helper damage tracking, framebuffer `dirty` callbacks, and fbdev mmap write tracking. It also cooperates with SHMEM caching policy through `map_wc` by setting write-combine VMA protections.

## Risks
The helper rejects `iosys_map` instances backed by I/O memory, so drivers with non-system mappings need generic emulation or another backend. `drm_fbdev_shmem_get_page()` relies on `shmem->pages` being present under the active vmap and warns if pages are absent. If deferred I/O setup fails, probe must clear helper framebuffer/buffer state and release the client buffer to avoid stale state. Userspace opens hold the driver module, but fbcon opens intentionally do not.

## Test/Build Signals
Build signals include GEM SHMEM helper, DRM fb helper, and fb deferred-I/O support. Runtime signals include successful `/dev/fb*` creation for SHMEM drivers, mmap write tracking through deferred I/O, correct write-combine mmap protection when `map_wc` is set, dirty callback invocation after damage, and clean vmap/client-buffer release on fbdev teardown.
