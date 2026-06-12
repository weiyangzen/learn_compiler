# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_debugfs.c

## Purpose
Creates per-tile debugfs directories and common tile diagnostic files.

## Important APIs/Data Structures
Exports `xe_tile_debugfs_register()`, `xe_tile_debugfs_simple_show()`, and `xe_tile_debugfs_show_with_rpm()`. It registers VF-safe `ggtt` and `sa_info` files and optional `vram_mm` TTM manager debugfs.

## Control Flow
Registration creates `tileN` under the DRM minor debugfs root, stores `struct xe_tile *` in the directory inode private data, creates debugfs info files, and adds VRAM manager debugfs when VRAM exists. Show helpers recover the tile from the parent dentry and invoke a typed print callback, optionally under runtime PM.

## Dependencies
Depends on Linux debugfs, DRM debugfs helpers, GGTT dumping, runtime PM, suballocator debug dumping, and TTM VRAM manager debugfs.

## Integration Points
Used by global debugfs setup and reused by SR-IOV PF tile debugfs to print tile-specific data through the same callback convention.

## Risks
The callback convention relies on `d_inode->i_private` being set on the tile directory; files created in a different layout will resolve the wrong tile. Debugfs is best-effort, so callers should not depend on file creation success.

## Test/Build Signals
Verify `tile0/ggtt`, `tile0/sa_info`, and `tile0/vram_mm` on DGFX; test runtime-suspended reads and multi-tile directory naming.
