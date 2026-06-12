# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_throttle.c

## Purpose
Exposes GT frequency throttle status and reasons through sysfs under `freq0/throttle`, with platform-specific reason sets.

## Important APIs/data structures
Exports `xe_gt_throttle_get_limit_reasons` and `xe_gt_throttle_init`. `struct throttle_attribute` extends `kobj_attribute` with a register bit mask. Static attribute groups define common and Crescent Island-specific reason files.

## Control flow
Reads choose the media or GT performance limit reasons register, mask by platform, and return boolean status per reason. The aggregate `reasons` file reads the register once and emits all matching reason names or `none`. Init creates the platform group and registers managed cleanup.

## Dependencies
Depends on GT sysfs kobject helpers, platform definitions, GT MMIO registers/masks, runtime PM guard, and sysfs attribute APIs.

## Integration points
Requires `gt->freq` sysfs kobject as parent and `kobj_to_gt` traversal through the frequency device parent. Admin tooling can monitor `reasons` to avoid races from separate status/reason reads.

## Risks
Unknown reason bits trigger a DRM warning and return `none`, which can hide new hardware bits until attribute tables are updated. Parent kobject assumptions must match sysfs layout.

## Test/build signals
Validate sysfs group creation/removal, platform-specific attributes on Crescent Island, media vs main GT register selection, and aggregate reason formatting.
