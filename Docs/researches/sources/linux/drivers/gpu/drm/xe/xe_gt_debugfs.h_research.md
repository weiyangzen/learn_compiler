# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_debugfs.h

## Purpose
`xe_gt_debugfs.h` declares GT debugfs registration and reusable show callbacks for GT-scoped DRM info files.

## Important APIs and Data Structures
The public functions are `xe_gt_debugfs_register`, `xe_gt_debugfs_simple_show`, and `xe_gt_debugfs_show_with_rpm`. The header forward-declares `struct seq_file` and `struct xe_gt`.

## Control Flow
Callers register the GT debugfs directory through `xe_gt_debugfs_register`. Other debugfs lists can reuse the show callbacks by storing a GT printer function in the info-list data field.

## Dependencies
The header has no direct includes beyond guards and forward declarations, avoiding extra debugfs dependencies for consumers.

## Integration Points
Used by GT debugfs setup and potentially by other GT-specific debugfs modules that want consistent printer dispatch and runtime PM handling.

## Risks
The show callbacks rely on the parent dentry inode private data pointing to `struct xe_gt`; users must create debugfs directories with that convention.

## Test and Build Signals
Compilation validates function signatures. Runtime validation comes from successful GT debugfs file reads using both simple and runtime-PM-wrapped callbacks.
