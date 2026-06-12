# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sysfs.c

## Purpose
Creates the sysfs kobject representing a GT under its tile sysfs directory.

## Important APIs/data structures
Exports `xe_gt_sysfs_init`. Uses `struct kobj_gt`, a custom `kobj_type` with `kobj_sysfs_ops`, and a release callback that frees the allocated wrapper.

## Control flow
Initialization allocates `kobj_gt`, initializes the embedded kobject, stores the GT pointer, adds it as `gt%d` below `tile->sysfs`, stores the kobject in `gt->sysfs`, and registers managed cleanup that calls `kobject_put`.

## Dependencies
Depends on Linux kobject/sysfs, DRM device-managed cleanup, GT/tile/device structures.

## Integration points
Other sysfs feature modules use `gt->sysfs` as a parent or use `kobj_to_gt` from the header to recover GT state from sysfs callbacks.

## Risks
Failure after `kobject_add` must release the kobject exactly once; this code uses `kobject_put` on add failure and devm cleanup on success.

## Test/build signals
Runtime sysfs should show `gtN` under the tile directory. Driver unload should release the kobject without leaks or use-after-free.
