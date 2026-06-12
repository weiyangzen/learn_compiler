# Research: sources/linux/drivers/gpu/drm/i915/i915_sysfs.h

## Purpose
`i915_sysfs.h` declares the sysfs setup, teardown, and kernel-device conversion entry points for i915.

## Important APIs/data structures
The header forward-declares `struct device` and `struct drm_i915_private`, then declares `kdev_minor_to_i915()`, `i915_setup_sysfs()`, and `i915_teardown_sysfs()`.

## Control flow
There is no control flow in the header. Driver initialization calls setup after DRM primary device structures exist; teardown removes entries before device destruction.

## Dependencies
The header has minimal dependencies through forward declarations, leaving Linux sysfs and DRM details in the C implementation.

## Integration points
Driver load/unload paths and sysfs helper users include this header to expose i915 sysfs state.

## Risks
The main contract risk is lifecycle ordering around `drm.primary->kdev`; callers must only invoke setup/teardown when the primary device is valid.

## Test/build signals
Compilation verifies signatures. Runtime validation is through successful sysfs entry creation/removal in `i915_sysfs.c`.
