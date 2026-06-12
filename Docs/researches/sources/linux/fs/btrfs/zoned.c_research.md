# Research: sources/linux/fs/btrfs/zoned.c

## Purpose
`zoned.c` implements Btrfs zoned-mode behavior for host-managed zoned block devices and emulated zones on regular devices. It discovers zone geometry, validates zoned mount constraints, manages superblock log zones, tracks empty/active zones, reconstructs block-group write pointers, coordinates zone append writes, handles metadata write ordering, finishes and resets zones, and reports zoned statistics.

## Important APIs/Data Structures
- Constants define report batch size, special write-pointer sentinels, superblock log offsets, number of superblock log zones, default/minimum active-zone counts, supported zone-size range, and superblock sector count.
- `struct zone_info` is a local per-stripe summary of physical address, zone capacity, and allocation offset used while loading block groups.
- Device-zone discovery APIs include `btrfs_get_dev_zone_info_all_devices()`, `btrfs_get_dev_zone_info()`, `btrfs_destroy_dev_zone_info()`, and `btrfs_clone_dev_zone_info()`.
- Mount validation APIs include `btrfs_check_zoned_mode()` and `btrfs_check_mountopts_zoned()`.
- Superblock-log APIs include `btrfs_sb_log_location_bdev()`, `btrfs_sb_log_location()`, `btrfs_advance_sb_log()`, and `btrfs_reset_sb_log_zones()`.
- Allocation/write-pointer APIs include `btrfs_find_allocatable_zones()`, `btrfs_ensure_empty_zones()`, `btrfs_load_block_group_zone_info()`, `btrfs_calc_zone_unusable()`, and the exported-for-tests `btrfs_load_block_group_by_raid_type()`.
- I/O ordering APIs include `btrfs_use_zone_append()`, `btrfs_record_physical_zoned()`, `btrfs_finish_ordered_zoned()`, `btrfs_check_meta_write_pointer()`, `btrfs_zoned_issue_zeroout()`, and `btrfs_sync_zone_write_pointer()`.
- Active-zone lifecycle APIs include `btrfs_zone_activate()`, `btrfs_zone_finish()`, `btrfs_can_activate_zone()`, `btrfs_zone_finish_endio()`, `btrfs_schedule_zone_finish_bg()`, `btrfs_zone_finish_one_bg()`, `btrfs_zoned_activate_one_bg()`, and `btrfs_check_active_zone_reservation()`.
- Reclaim/relocation/stat APIs include `btrfs_zoned_reserve_data_reloc_bg()`, `btrfs_zoned_release_data_reloc_bg()`, `btrfs_free_zone_cache()`, `btrfs_zoned_should_reclaim()`, `btrfs_reset_unused_block_groups()`, and `btrfs_show_zoned_stats()`.

## Control Flow
During mount, zoned filesystems call device-zone discovery for each opened device. Regular devices can emulate zones from the existing device extent size, while zoned block devices are queried through `blkdev_report_zones_cached()`. Discovery fills sequential, empty, and active-zone bitmaps, optional zone cache, active-zone counters, and superblock log zone snapshots.

Zoned-mode validation rejects host-managed zoned devices without the incompat flag, requires equal zone sizes, validates queue limits, enforces stripe alignment to zone size, disables unsupported mount options, sets chunk allocation policy to zoned, and clamps max extent size to the zone-append limit.

Superblock handling uses pairs of sequential zones per mirror. `sb_write_pointer()` interprets empty/in-use/full combinations, compares generations when both log zones are full, and returns either the next write location or previous readable superblock location. Write paths reset a full target log zone when wrapping and `btrfs_advance_sb_log()` updates cached write pointers after writes.

Block-group loading maps the logical block group to physical stripes, reads each stripe zone write pointer, handles missing and conventional zones with sentinel offsets, optionally calculates the highest allocated extent for conventional zones, and then reconstructs `alloc_offset`/`zone_capacity` according to SINGLE, DUP, RAID1/1C*, RAID0, or RAID10 layout rules. Unsupported RAID5/6 profiles fail. Successful loads set metadata write pointer and active block-group list membership.

Data writes use zone append only for data inodes on sequential-zone block groups and avoid data relocation. After zone append completion, physical addresses are reflected into ordered checksums. Ordered extents are split or rewritten if zone append produced non-contiguous physical logical addresses.

Metadata writes are serialized by checking each extent buffer against the block group's metadata write pointer. The code can activate the target metadata/system block group, pivot away from a previous active one by waiting and finishing it, or return `-EAGAIN`/`-EBUSY` when holes or writeback state prevent safe submission.

Active-zone lifecycle code activates all physical zones backing a block group, respecting device active-zone limits and reserved metadata/system capacity. Finish paths wait for outstanding reservations/ordered extents/writeback when needed, issue `REQ_OP_ZONE_FINISH`, update block-group free/unusable accounting, clear relocation/tree-log markers, remove the block group from the active list, and wake zone-finish waiters.

Reclaim code reserves a dedicated data relocation block group, decides whether reclaim is needed by comparing device bytes used to total bytes, releases relocation block groups after writes complete, and resets fully unused block groups back to allocatable state.

## Dependencies
The file depends on Linux block zoned APIs, zone management operations, bitmap/bitops, block-device queue limits, memory-allocation context, atomics, vmalloc, workqueues, xarrays through buffer-tree traversal, and page-cache reads for superblock comparison. Local dependencies include Btrfs tree access, volume/chunk mapping, zoned declarations, disk I/O, block groups, device replace, space info, filesystem state, accessors, bio mapping, transactions, and sysfs.

## Integration Points
- Mount and device setup use `btrfs_get_dev_zone_info*()`, `btrfs_check_zoned_mode()`, and mount-option validation.
- Superblock read/write paths ask for zoned log locations and advance/reset log zones after writes.
- Chunk allocation calls `btrfs_find_allocatable_zones()` and `btrfs_ensure_empty_zones()` to avoid superblock locations and non-empty sequential zones.
- Block-group initialization calls `btrfs_load_block_group_zone_info()` and later `btrfs_calc_zone_unusable()`.
- Bio submission consults `btrfs_use_zone_append()` and `btrfs_record_physical_zoned()`; ordered-extent completion calls `btrfs_finish_ordered_zoned()`.
- Metadata writeback uses `btrfs_check_meta_write_pointer()` plus the zoned metadata I/O lock exposed in `zoned.h`.
- Device replace uses write-pointer sync and zeroout helpers to align target-zone write pointers with source zones.
- Space reclaim, relocation, sysfs/debug statistics, and active-zone reservation all rely on shared block-group and device-zone accounting.

## Risks
- Zone geometry must be power-of-two, within supported size bounds, equal across devices, and aligned to Btrfs stripe length; bad geometry causes mount failure.
- Active-zone accounting spans per-device atomics, reserved-zone counts, and block-group active lists; missed increments or decrements can deadlock allocation or exceed hardware limits.
- Superblock log zone state machines have invalid combinations; corruption returns `-EUCLEAN` and must not be silently repaired.
- Reconstructing write pointers across mixed sequential/conventional stripes and RAID layouts is sensitive to stripe order, partial stripes, missing devices, and degraded mounts.
- Metadata write-pointer holes can deadlock if the code waits while unsent I/O remains in allocated space; the implementation deliberately returns busy/again in those cases.
- Zone append can rewrite physical placement, so ordered checksum logical addresses and extent maps must be updated before completion.
- Resetting unused block groups assumes fully zone-unusable, unused block groups; partial resets would require tighter allocator coordination.

## Test/Build Signals
- Build signals include `CONFIG_BLK_DEV_ZONED` coverage, exported sanity-test access to `btrfs_load_block_group_by_raid_type()`, and prototype consistency with `zoned.h`.
- Mount tests should cover zoned flag absent/present, regular-device emulation, mixed device types, unequal zone sizes, unsupported mount options, queue-limit validation, and active-zone minimum failures.
- Superblock tests should cover empty, partially used, full/full generation comparison, wrap/reset, missing mirror log zones, and corrupted log-zone states.
- Block-group tests should cover SINGLE, DUP, RAID1/1C*, RAID0, RAID10, conventional/sequential mixtures, missing devices, last-allocated extent reconstruction, unsupported RAID5/6 rejection, and invalid write-pointer detection.
- Runtime I/O tests should cover zone append data writes, relocation writes using normal write, ordered extent splitting, metadata write-pointer `0`/`-EAGAIN`/`-EBUSY`, zone finish after endio, active-zone exhaustion, device replace write-pointer sync, zeroout, reclaim threshold, and unused block-group reset.
