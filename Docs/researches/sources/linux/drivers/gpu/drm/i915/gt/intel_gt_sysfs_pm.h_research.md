# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.h

## Purpose
This header declares the GT PM sysfs initialization entry point.

## Important APIs/data structures
It declares `intel_gt_sysfs_pm_init(struct intel_gt *gt, struct kobject *kobj)` and includes the GT type and kobject definitions needed for the signature.

## Control flow
No executable flow is defined in the header.

## Dependencies
It includes Linux `kobject.h` and `intel_gt_types.h`.

## Integration points
`intel_gt_sysfs.c` calls this for root legacy sysfs and per-GT sysfs objects.

## Risks
The same API serves two object kinds; callers must pass the intended kobject so the implementation can route attribute behavior correctly.

## Test/build signals
Compile coverage validates declaration consistency. Runtime signals are indirect through PM sysfs creation.
