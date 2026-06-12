# Research: sources/linux/drivers/md/dm-zone.c

## Purpose

`dm-zone.c` provides Device Mapper core support for block-layer zoned devices. It is not the `dm-zoned` target implementation; it is shared infrastructure used by mapped devices that expose or consume zoned block semantics. Its responsibilities are zone-report forwarding and remapping, zone append capability selection, zone-resource limit calculation, zone revalidation for write-plug resources, zone append completion adjustment, and reset-all emulation support.

## Important APIs/Data Structures

- `dm_blk_report_zones()` is the mapped-device `.report_zones` block operation. It obtains the live table unless zone revalidation is running against an unpublished table.
- `dm_report_zones()` is exported for zoned targets. It wraps `blkdev_report_zones()` and uses `dm_report_zones_cb()` to remap zone starts and write pointers into the DM target address space.
- `dm_is_zone_write()` classifies writes that matter for zoned ordering: non-flush `REQ_OP_WRITE` and `REQ_OP_WRITE_ZEROES` with nonzero sectors.
- `dm_revalidate_zones()` temporarily exposes an in-progress table through `md->zone_revalidate_map` so `blk_revalidate_disk_zones()` can call back into DM before the table is live.
- `dm_set_zones_restrictions()` and `dm_finalize_zone_settings()` adjust queue limits, zone append emulation flags, and zoned feature exposure.
- `dm_zone_endio()` fixes the original bio sector after `REQ_OP_ZONE_APPEND`, using the offset returned by the lower device.
- `dm_zone_get_reset_bitmap()` builds a bitmap of zones requiring reset for reset-all emulation.

Local helper state includes `struct dm_device_zone_count` for counting mapped versus total sequential zones and `struct dm_zone_resource_limits` for accumulating open/active zone limits.

## Control Flow

Zone reports flow from the block layer into `dm_blk_report_zones()`, through `dm_blk_do_report_zones()`, and then to each target's `report_zones` operation. Target implementations normally call `dm_report_zones()`, which reports lower-device zones and lets `dm_report_zones_cb()` discard zones outside the target, translate `start`/`wp`, run an optional internal callback, and finally call `disk_report_zone()`.

Queue setup calls `dm_set_zones_restrictions()`. That function decides whether native zone append can be used for every target and then iterates target devices to count mapped sequential zones and derive reliable `max_open_zones` and `max_active_zones`. If no sequential zones are mapped, the mapped device is made regular by clearing zoned limits and `BLK_FEAT_ZONED`. After restrictions are set, `dm_finalize_zone_settings()` stores whether the mapped device must emulate zone append.

Zone reset-all emulation asks `dm_zone_get_reset_bitmap()` to perform an internal zone report with `dm_zone_need_reset_cb()`, setting bits only for zones that are neither conventional, empty, read-only, nor offline.

## Dependencies

This file depends on DM core internals from `dm-core.h` and internal declarations from `dm.h`. It uses block-layer zoned APIs such as `blkdev_report_zones()`, `blk_revalidate_disk_zones()`, `bdev_is_zoned()`, `queue_emulates_zone_append()`, `disk_report_zone()`, and zone queue limits. It also relies on target methods such as `report_zones` and `iterate_devices`.

## Integration Points

`dm.c` registers `dm_blk_report_zones` in `dm_blk_dops`, calls `dm_zone_endio()` from clone completion, uses `dm_is_zone_write()` to avoid unsafe requeues, and uses `dm_zone_get_reset_bitmap()` for reset-all emulation. `dm.h` declares the public internal prototypes and supplies no-op fallbacks when zoned support is disabled. DM targets integrate by implementing `report_zones`, setting `emulate_zone_append`, and exposing their component devices through `iterate_devices`.

## Risks

The key risk is incorrect address translation. `dm_report_zones_cb()` must remap both zone start and non-conventional write pointer consistently or upper layers will issue writes and resets to wrong logical locations. Another risk is unreliable zone-resource limits when a target maps only part of an underlying zoned device; the code warns but cannot prove whether another mapped device shares the same resources. Existing zone write-plug resources constrain future table reloads: zone size changes or switching back to native append can be rejected. Requeueing zoned writes is particularly risky and is guarded elsewhere with `dm_is_zone_write()`.

## Test/Build Signals

Build coverage requires `CONFIG_BLK_DEV_ZONED`; otherwise `dm.h` replaces several hooks with stubs. Runtime signals include `DMINFO` on native versus emulated zone append, `DMERR` from failed zone revalidation or reset bitmap generation, and `DMWARN` when limits may be unreliable or zone plug resources block a reload. Useful behavioral tests include zone report translation across multiple targets, reload attempts with changed zone size, reset-all emulation on mixed zone states, and completion of zone append writes with adjusted original-sector reporting.
