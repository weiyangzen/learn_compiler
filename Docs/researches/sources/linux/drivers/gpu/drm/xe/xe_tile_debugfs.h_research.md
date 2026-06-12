# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_debugfs.h

## Purpose
Declares tile debugfs registration and reusable show callbacks.

## Important APIs/Data Structures
The header exposes `xe_tile_debugfs_register()`, `xe_tile_debugfs_simple_show()`, and `xe_tile_debugfs_show_with_rpm()` for `struct xe_tile` debugfs files.

## Control Flow
Debugfs users register tile directories and can create `drm_info_list` entries whose data field is a tile printer callback.

## Dependencies
Forward-declares `seq_file` and `xe_tile`.

## Integration Points
Included by common tile debugfs and tile SR-IOV PF debugfs.

## Risks
Callers must match the expected dentry private-data layout or the reusable show callbacks will dereference the wrong object.

## Test/Build Signals
Compile debugfs users and read files using both simple and runtime-PM show helpers.
