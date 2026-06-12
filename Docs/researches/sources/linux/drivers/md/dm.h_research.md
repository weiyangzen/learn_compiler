# Research: sources/linux/drivers/md/dm.h

## Purpose

`dm.h` is the internal Device Mapper header shared by core DM files and targets. It declares table, target registry, mapped-device lifecycle, suspend/resume, sysfs, built-in target, mempool, kcopyd, zoned, and helper interfaces used within `drivers/md`.

## Important APIs/Data Structures

- `struct dm_dev_internal` stores a lower-device list node, refcount, and `struct dm_dev *`.
- Suspend/status flags include `DM_SUSPEND_LOCKFS_FLAG`, `DM_SUSPEND_NOFLUSH_FLAG`, and `DM_STATUS_NOFLUSH_FLAG`.
- Table APIs include target lookup, event callbacks, queue-limit calculation, target suspend/resume iteration, target type inspection, wildcard/singleton helpers, and device-list access.
- Target classification macros distinguish bio-based, request-based, and hybrid target types.
- Zoned APIs declare `dm_set_zones_restrictions()`, `dm_revalidate_zones()`, `dm_finalize_zone_settings()`, `dm_zone_endio()`, `dm_blk_report_zones()`, `dm_is_zone_write()`, and `dm_zone_get_reset_bitmap()`, with stubs when `CONFIG_BLK_DEV_ZONED` is disabled.
- Mapped-device APIs declare create/destroy/open-count/deletion/device-reference/uevent operations and internal suspend/resume functions.
- Helper APIs include target registry, argument splitting, sysfs hooks, linear/stripe init/map functions, mempool cleanup, reserved bio-based I/O calculation, and hash-lock helpers.

## Control Flow

The header does not contain runtime control flow beyond small inline helpers, but it defines the call graph used by the DM core. `dm.c` calls table functions while submitting I/O, binding tables, and suspending devices. Target implementations call lifecycle and helper functions to acquire devices, submit remapped bios, check suspend state, and report capabilities. Zoned functions are conditionally available so core code can compile in both zoned and non-zoned builds.

## Dependencies

The header includes Linux filesystem, Device Mapper, list, module parameter, block, backing-device, geometry, completion, kobject, refcount, and log2 headers. It also includes `dm-stats.h` and forward-declares core DM structures to avoid exposing their full layouts.

## Integration Points

`dm.c`, `dm-zone.c`, DM table code, target registry code, sysfs/interface code, and many target implementations rely on this file for internal prototypes. The hash-lock helpers provide a shared way to map sectors to lock indexes. The zoned conditional block is the bridge between ordinary DM builds and `CONFIG_BLK_DEV_ZONED` functionality.

## Risks

Because this is an internal interface, signature changes have broad blast radius across DM core and targets. The zoned stubs must remain behaviorally safe when zoned support is absent; for example `dm_is_zone_write()` returns false and `dm_has_zone_plugs()` returns false. Target classification macros assume function-pointer presence accurately reflects target capabilities. Hash-lock helpers require power-of-two lock counts, which `dm_num_hash_locks()` supplies.

## Test/Build Signals

Build coverage comes from compiling DM with different feature sets: bio-based targets, request-based targets, zoned support enabled/disabled, stats, sysfs, and built-in linear/stripe targets. Useful validation is mostly indirect: all users of declared APIs must link, zoned-disabled builds must compile through stubs, and target reload/suspend paths must see consistent table and mapped-device interfaces.
