# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_sysfs.h

## Purpose
This header exposes GT sysfs helpers for object identification, kobject-to-GT conversion, registration, unregistration, and shared drvdata lookup.

## Important APIs/data structures
It declares `is_object_gt`, `kobj_to_i915`, `intel_gt_sysfs_register`, `intel_gt_sysfs_unregister`, and `intel_gt_sysfs_get_drvdata`. It defines inline `kobj_to_gt()` using `container_of(kobj, struct intel_gt, sysfs_gt)`.

## Control flow
No runtime flow beyond the inline conversion exists. Callers rely on `intel_gt_sysfs_get_drvdata()` implementation to distinguish per-GT sysfs objects from legacy parent-device attributes.

## Dependencies
It includes ctype and kobject headers, `i915_gem.h` for `GEM_BUG_ON()`, and `intel_gt_types.h`.

## Integration points
GT sysfs registration and PM sysfs attribute handlers use this header to map sysfs callbacks back to GT objects.

## Risks
`kobj_to_gt()` is only valid for `gt->sysfs_gt`, not arbitrary parent/device kobjects. Misuse would produce invalid container pointers.

## Test/build signals
Compile coverage validates type access. Runtime signals include correct per-GT sysfs attribute routing.
