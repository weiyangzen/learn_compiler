# Research: sources/linux/drivers/gpu/drm/drm_gem_ttm_helper.c

## Purpose

This file provides small adapter helpers between DRM GEM objects and TTM buffer objects. It supplies debug printing, vmap/vunmap, mmap, and dumb-map-offset helpers for GEM drivers whose storage and placement are managed by TTM.

## Important APIs/Data Structures

- `drm_gem_ttm_of_gem()` is used to retrieve the embedded `struct ttm_buffer_object` from a GEM object.
- `drm_gem_ttm_print_info()` prints TTM placement flags and bus offset information for GEM debug output.
- `drm_gem_ttm_vmap()` and `drm_gem_ttm_vunmap()` wrap `ttm_bo_vmap()` and `ttm_bo_vunmap()`.
- `drm_gem_ttm_mmap()` wraps `ttm_bo_mmap_obj()` as a GEM object mmap callback.
- `drm_gem_ttm_dumb_map_offset()` returns the GEM VMA-node offset for a TTM-backed dumb buffer handle.

## Control Flow

- Debug printing obtains the TTM BO from the GEM object, prints the active resource placement bits with human-readable names, and prints the bus offset when the placement is I/O memory.
- vmap and vunmap are direct pass-throughs to TTM using the derived BO pointer.
- mmap calls `ttm_bo_mmap_obj()`. On success, it drops the GEM reference that the generic GEM mmap path took because TTM manages its own mmap object reference accounting.
- dumb map offset looks up the GEM handle in the caller's file, returns `drm_vma_node_offset_addr(&gem->vma_node)`, and drops the lookup reference.

## Dependencies

- TTM APIs provide buffer object placement, vmap/vunmap, mmap, and TT metadata.
- GEM core provides object lookup, VMA-node offsets, debug-printer integration, and mmap dispatch into object funcs.
- DRM print helpers format placement bit names and debugfs-style output.

## Integration Points

- TTM-based GEM drivers can set these functions in `struct drm_gem_object_funcs`.
- Dumb-buffer implementations can use `drm_gem_ttm_dumb_map_offset()` as the `drm_driver.dumb_map_offset` callback.
- VRAM helper objects in this work item use `drm_gem_ttm_mmap()` and `drm_gem_ttm_print_info()` in their default GEM object funcs.

## Risks

- The mmap helper deliberately drops a GEM object reference after TTM mmap succeeds; doing this in a non-TTM mmap flow would undercount object lifetime.
- `drm_gem_ttm_dumb_map_offset()` assumes the object has a valid VMA node offset already managed by the TTM/GEM setup.
- Debug printing reads `bo->resource`; callers need a valid TTM BO resource when printing placement state.
- These are adapters, not policy helpers. Placement decisions, migration, eviction, and memory accounting are owned by the driver and TTM setup outside this file.

## Test/Build Signals

- Build signal: TTM-backed GEM drivers link object funcs for print info, mmap, vmap, and vunmap.
- mmap signal: userspace mapping of a TTM-backed GEM object should be handled by TTM and avoid double GEM/TTM reference accounting.
- dumb-buffer signal: map-offset ioctl should return a usable fake offset for a TTM-backed handle.
- Debug signal: debugfs or printer output should include placement labels such as system, tt, vram, cached, wc, pinned, or topdown when present.
