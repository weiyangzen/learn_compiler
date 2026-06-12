# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.c

## Purpose
This file adds a per-GT debugfs view that dumps all initialized engines.

## Important APIs/data structures
The public registration API is `intel_gt_engines_debugfs_register`. The `engines` seq-file show path iterates `struct intel_engine_cs` objects with `for_each_engine()` and passes a `drm_printer` to `intel_engine_dump()`.

## Control flow
Registration creates a single `engines` debugfs file through `intel_gt_debugfs_register_files()`. Reading the file walks the GT engine array and dumps each engine with its name.

## Dependencies
It includes engine helpers, `intel_gt.h`, `intel_gt_debugfs.h`, and its own header.

## Integration points
`intel_gt_debugfs_register()` delegates engine debugfs creation here for each GT debugfs root.

## Risks
The show path assumes engines are initialized and stable while debugfs is active. It is observational but can expose inconsistent data if called during teardown without proper higher-level debugfs lifetime guarantees.

## Test/build signals
Build coverage catches debugfs and engine dump API drift. Runtime signals include a readable `gtN/engines` file showing each initialized engine.
