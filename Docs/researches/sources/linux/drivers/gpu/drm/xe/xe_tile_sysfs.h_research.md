# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sysfs.h

## Purpose
Declares tile sysfs initialization and the kobject-to-tile helper.

## Important APIs/Data Structures
Exposes `xe_tile_sysfs_init()` and inline `kobj_to_tile()` which converts a `struct kobject` embedded in `struct kobj_tile` back to the owning tile.

## Control Flow
Tile initialization creates the kobject, and sysfs attribute callbacks use `kobj_to_tile()` to locate tile state.

## Dependencies
Includes `xe_tile_sysfs_types.h`.

## Integration Points
Used by tile initialization and tile sysfs attribute providers such as VRAM frequency.

## Risks
`kobj_to_tile()` assumes the kobject is the embedded base member of `struct kobj_tile`; it is unsafe for arbitrary kobjects.

## Test/Build Signals
Compile tile sysfs users and read tile attributes to validate callback object recovery.
