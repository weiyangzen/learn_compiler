# Research: sources/linux/drivers/gpu/drm/i915/gt/sysfs_engines.h

## Purpose
This header declares the engine sysfs registration function for i915 GT code.

## Important APIs/Data Structures
It forward declares `struct drm_i915_private` and declares `intel_engines_add_sysfs(struct drm_i915_private *i915)`.

## Control Flow
There is no executable flow. Including code calls the declaration after engine discovery/initialization to populate sysfs.

## Dependencies
The header has only a guard and the i915 private forward declaration; implementation dependencies live in `sysfs_engines.c`.

## Integration Points
It is the local interface between driver initialization code and the engine sysfs implementation.

## Risks
The function is void and setup is best-effort, so callers cannot detect partial sysfs publication through this interface.

## Test/Build Signals
Build success confirms the declaration matches the implementation. Runtime signals are produced by `sysfs_engines.c`.
