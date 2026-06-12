# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_debugfs.c

## Purpose
This file creates the per-GT debugfs root and core GT debugfs files for reset and MCR steering visibility.

## Important APIs/data structures
Public APIs are `intel_gt_debugfs_register`, `intel_gt_debugfs_register_files`, `intel_gt_debugfs_reset_show`, and `intel_gt_debugfs_reset_store`. It uses `struct intel_gt_debugfs_file`, `DEFINE_SIMPLE_ATTRIBUTE`, `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE`, and `drm_printer`.

## Control flow
`intel_gt_debugfs_register()` creates `gtN` below the DRM debugfs root, registers core files, then delegates to engines, PM, SSEU, and uc debugfs registration. The reset read reports terminal wedge state as 0/1; the reset write waits for reset backoff to clear and calls GT error handling with an engine mask. The steering file prints MCR steering tables.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_debugfs.h`, engine debugfs, MCR, PM debugfs, SSEU debugfs, and uc debugfs.

## Integration points
Registration is called from `intel_gt_driver_register()`. `intel_gt_debugfs_register_files()` is the shared helper used by PM and engine debugfs to create conditionally visible files.

## Risks
Debugfs reset is a manual control path that can wedge/reset engines; it must wait for reset backoff to avoid overlapping reset handling. File visibility depends on each file's `eval` callback and private data being the expected GT pointer.

## Test/build signals
Build coverage validates debugfs macros and file operations. Runtime signals include `gtN` debugfs directory creation, readable `reset`/`steering`, and successful conditional file creation without invalid private data.
