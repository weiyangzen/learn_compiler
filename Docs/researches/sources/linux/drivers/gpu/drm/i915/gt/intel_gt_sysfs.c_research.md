# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_sysfs.c

## Purpose
This file registers and unregisters per-GT sysfs kobjects and preserves legacy root-device PM sysfs files for GT0.

## Important APIs/data structures
Public APIs are `is_object_gt`, `intel_gt_sysfs_get_drvdata`, `intel_gt_sysfs_register`, and `intel_gt_sysfs_unregister`. It defines a GT kobject type with an `id` default attribute and stores per-GT `.defaults` kobjects in `gt->sysfs_defaults`.

## Control flow
Registration first creates legacy parent-device PM files for root GT only. It then initializes and adds `gt%d` under `i915->sysfs_gt`, creates a `.defaults` child, and calls GT PM sysfs initialization for the per-GT kobject. Failure drops the GT kobject and logs a warning. Unregister puts `.defaults` and the GT kobject.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_print.h`, `intel_gt_sysfs.h`, `intel_gt_sysfs_pm.h`, GT types, i915 sysfs helpers, and RC6 support.

## Integration points
`intel_gt_driver_register()` calls registration, and `intel_gt_driver_unregister()` calls unregister. `intel_gt_sysfs_pm.c` uses `is_object_gt()` and `intel_gt_sysfs_get_drvdata()` to share per-GT and legacy-device attribute handlers.

## Risks
`is_object_gt()` treats any kobject name starting with `gt` as a GT object, so naming assumptions matter. Sysfs lifetime depends on kobject puts during failure and unregister. Legacy attributes intentionally only attach for root GT to avoid duplicates.

## Test/build signals
Build coverage validates kobject/sysfs API usage. Runtime signals include `/gt/gtN/id`, per-GT PM files, `.defaults`, and no sysfs warnings during register/unregister.
