# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.h

## Purpose
This header declares per-GT engine debugfs registration.

## Important APIs/data structures
It forward-declares `struct intel_gt` and `struct dentry`, and declares `intel_gt_engines_debugfs_register()`.

## Control flow
There is no executable flow in this header.

## Dependencies
It intentionally has no includes beyond its guard.

## Integration points
The core GT debugfs registration includes this header to add the engine dump file under each `gtN` directory.

## Risks
The API assumes callers provide an already created GT debugfs root dentry.

## Test/build signals
Compile coverage validates declaration/definition consistency and caller includes.
