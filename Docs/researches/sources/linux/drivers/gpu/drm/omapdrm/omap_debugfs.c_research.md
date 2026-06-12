# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_debugfs.c

## Purpose
This file registers omapdrm debugfs views for GEM objects, DRM MM mappings, framebuffer descriptions, and DMM/TILER allocation maps when available.

## Important APIs/Data Structures
Important functions are `gem_show()`, `mm_show()`, optional `fb_show()`, and public `omap_debugfs_init()`. It uses `struct drm_info_list` arrays `omap_debugfs_list` and `omap_dmm_debugfs_list`. The views call `omap_gem_describe_objects()`, `drm_mm_print()`, `omap_framebuffer_describe()`, `dmm_is_available()`, and `tiler_map_show()`.

## Control Flow
`omap_debugfs_init()` creates generic debugfs files on the DRM minor root, then conditionally creates `tiler_map` if the DMM/TILER device is initialized. Show callbacks pull the DRM device from the info node, lock the relevant lists, and print current object/MM/framebuffer state.

## Dependencies
It depends on `CONFIG_DEBUG_FS`, DRM debugfs, seq_file, framebuffer helper types, `omap_drv.h`, and `omap_dmm_tiler.h`. The framebuffer view is additionally conditional on `CONFIG_DRM_FBDEV_EMULATION`.

## Integration Points
`omap_drv.c` hooks `omap_debugfs_init()` into the DRM driver when debugfs is enabled. GEM, framebuffer, and DMM/TILER subsystems provide the actual describe/show helpers.

## Risks
Debugfs callbacks assume helper state exists for fbdev when the fb view is enabled; if called during teardown, stale helper state would be dangerous. GEM list access relies on `priv->list_lock`. DMM map output is only registered when `dmm_is_available()` is true at init time.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_DEBUG_FS` and fbdev emulation. Runtime signals include populated `gem`, `mm`, optional `fb`, and optional `tiler_map` files with coherent output and no lockdep warnings.
