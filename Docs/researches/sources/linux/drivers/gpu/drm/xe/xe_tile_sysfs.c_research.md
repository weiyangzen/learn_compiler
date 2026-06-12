# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sysfs.c

## Purpose
Creates per-tile sysfs kobjects and initializes tile-specific sysfs attributes.

## Important APIs/Data Structures
Exports `xe_tile_sysfs_init()`. It allocates `struct kobj_tile`, attaches it under the device kobject as `tile%d`, stores `tile->sysfs`, initializes VRAM frequency sysfs, and registers devm cleanup.

## Control Flow
Tile noalloc initialization calls this after VRAM manager and pagemap cache setup. On failure it drops the kobject; on success device-managed cleanup puts it at driver teardown.

## Dependencies
Depends on Linux kobject/sysfs APIs, DRM managed cleanup, Xe device/tile types, runtime PM header availability, and `xe_vram_freq_sysfs_init()`.

## Integration Points
Provides the parent kobject for tile attributes such as VRAM frequency and lets sysfs callbacks recover the tile through `kobj_to_tile()`.

## Risks
Error handling must balance `kobject_init()`/`kobject_add()` with `kobject_put()`. Adding child sysfs groups before `tile->sysfs` is assigned or after cleanup would break callbacks.

## Test/Build Signals
Probe should create `/sys/.../tile0` and VRAM frequency attributes where applicable. Test error injection in allocation/add/child init paths.
