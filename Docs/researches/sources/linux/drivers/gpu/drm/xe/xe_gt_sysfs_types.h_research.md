# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sysfs_types.h

## Purpose
Defines the wrapper object connecting a Linux kobject to a GT pointer for sysfs operations.

## Important APIs/data structures
`struct kobj_gt` contains an embedded `struct kobject base` and `struct xe_gt *gt`.

## Control flow
The sysfs implementation allocates this wrapper, initializes `base`, stores `gt`, and later recovers `gt` through container lookup.

## Dependencies
Depends on Linux kobject definitions and forward-declares `struct xe_gt`.

## Integration points
Shared by GT sysfs initialization and any attribute code that needs to map sysfs callbacks to a GT.

## Risks
The embedded-kobject pattern requires the release callback to free the wrapper, not the kobject alone.

## Test/build signals
Kobject lifetime issues show up on driver unload or failed sysfs registration paths.
