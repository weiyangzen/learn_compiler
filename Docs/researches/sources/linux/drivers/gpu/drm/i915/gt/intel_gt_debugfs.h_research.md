# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_debugfs.h

## Purpose
This header defines reusable helpers for per-GT debugfs files and declares the GT debugfs registration/reset API.

## Important APIs/data structures
Macros `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE` and `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE_WITH_SIZE` generate single-open seq-file operations. `struct intel_gt_debugfs_file` carries a name, file operations, and optional visibility predicate. Public declarations include GT debugfs registration and reset show/store helpers.

## Control flow
The macros generate `open` handlers that bind `inode->i_private` to `seq_file->private`, then use standard `seq_read`, `seq_lseek`, and `single_release`.

## Dependencies
It includes Linux file definitions and forward-declares `struct intel_gt`.

## Integration points
Core, PM, and engine debugfs files all use these macros and `intel_gt_debugfs_register_files()` to share creation logic and GT private data handling.

## Risks
The generated file operations assume the show function name convention and that `inode->i_private` is valid for the file. Size-aware users must provide a safe size callback.

## Test/build signals
Compile coverage catches macro naming mismatches. Runtime signals are successful opening and reading of per-GT debugfs seq files.
