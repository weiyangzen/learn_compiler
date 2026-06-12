# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sysfs.h

## Purpose
Declares GT sysfs initialization and provides a helper to recover `struct xe_gt` from a GT kobject.

## Important APIs/data structures
Includes `xe_gt_sysfs_types.h`, declares `xe_gt_sysfs_init`, and defines inline `kobj_to_gt`.

## Control flow
Sysfs initialization creates the kobject; sysfs attribute callbacks can use `kobj_to_gt` to reach GT state.

## Dependencies
Relies on `struct kobj_gt` layout from the types header.

## Integration points
Used by GT sysfs setup and modules such as throttle sysfs that traverse kobjects to GT pointers.

## Risks
`kobj_to_gt` assumes the kobject is the embedded `base` member of `struct kobj_gt`; passing unrelated kobjects is invalid.

## Test/build signals
Build users of `kobj_to_gt` and inspect sysfs callbacks for correct parent kobject assumptions.
