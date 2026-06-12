# Research: sources/linux/include/drm/drm_gem_ttm_helper.h

## Purpose
`drm_gem_ttm_helper.h` declares small adapters between GEM object callbacks and TTM buffer objects.

## Important APIs/Data Structures
`drm_gem_ttm_of_gem()` converts a GEM object pointer to its containing `ttm_buffer_object` through the TTM base. APIs include `drm_gem_ttm_print_info()`, `drm_gem_ttm_vmap()`, `drm_gem_ttm_vunmap()`, `drm_gem_ttm_mmap()`, and `drm_gem_ttm_dumb_map_offset()`.

## Control Flow
TTM-backed drivers use these helpers as GEM object funcs or driver dumb-map callback. GEM-level operations are forwarded into TTM BO mapping, mmap, and diagnostic paths.

## Dependencies
It includes `linux/container_of.h`, `drm_device.h`, `drm_gem.h`, and `drm/ttm/ttm_bo.h`, and forward-declares `iosys_map`.

## Integration Points
It integrates GEM core with TTM BOs, VRAM helpers, dumb-buffer mmap offsets, debug printing, and framebuffer CPU mapping paths.

## Risks
The container conversion assumes the GEM object is embedded as `ttm_buffer_object.base`; using it on non-TTM GEM objects is invalid. TTM placement and reservation locking constraints are not expressed in this header.

## Test/Build Signals
Tests should cover TTM GEM vmap/vunmap, mmap, dumb map offset, info printing, and invalid usage prevention through driver type discipline.
