# Research: sources/linux/fs/btrfs/zoned.h

## Purpose
`zoned.h` declares the Btrfs zoned-mode interface and inline helpers. It exposes zoned device metadata, exported zoned operations when `CONFIG_BLK_DEV_ZONED` is enabled, no-op or error stubs when disabled, and common helpers for zone type checks, empty-zone bits, active metadata locks, relocation locks, and full-zone detection.

## Important APIs/Data Structures
- `BTRFS_DEFAULT_RECLAIM_THRESH` defines the default reclaim threshold percentage.
- `struct btrfs_zoned_device_info` stores zone size/shift/count, active-zone limits and reservations, active-zone counter, sequential/empty/active bitmaps, optional `blk_zone` cache, and cached superblock log zones.
- Enabled-build declarations cover device-zone discovery/destruction/cloning, zoned-mode validation, superblock log location/update/reset, allocatable-zone search, zone reset/empty checks, block-group zone info loading, zone append selection, physical recording, metadata write-pointer checking, zeroout, write-pointer sync, activation/finish, data relocation reservation/release, reclaim, unused block-group reset, and stats reporting.
- Disabled-build inline stubs preserve call sites by returning success, false, true, or `-EOPNOTSUPP` depending on whether the operation is meaningful without block-zoned support.
- Always-available inline helpers include `btrfs_dev_is_sequential()`, `btrfs_dev_is_empty_zone()`, empty-zone bit setters/clearers, `btrfs_check_device_zone_type()`, `btrfs_check_super_location()`, `btrfs_can_zone_reset()`, metadata I/O lock/unlock, tree-log block-group clearing, data relocation lock/unlock, and `btrfs_zoned_bg_is_full()`.

## Control Flow
When zoned support is compiled in, external code calls the function declarations implemented in `zoned.c`. When it is not compiled in, the inline stubs allow non-zoned filesystems to build normally and reject an actual zoned filesystem in `btrfs_check_zoned_mode()`.

Callers use the device bit helpers to answer quick questions from cached zone state: whether a physical address is sequential, whether a zone is empty, and whether a range can be reset. Mount/device validation uses `btrfs_check_device_zone_type()` to allow regular devices in zoned emulation but reject host-managed zoned devices in non-zoned mode.

Metadata and data relocation paths use the lock helpers only when the filesystem is zoned. Block-group users call `btrfs_zoned_bg_is_full()` after asserting zoned mode to compare `alloc_offset` with `zone_capacity`.

## Dependencies
The header depends on Linux types, atomics, block-device and block-zoned definitions, errno, spinlocks, mutexes, and seq-file output. Local includes provide Btrfs messages, volume/device structures, disk I/O constants, block-group fields, and inode/root helpers.

## Integration Points
- `volumes.h` embeds `struct btrfs_zoned_device_info *zone_info` in each `btrfs_device`, and this header includes volume definitions for device/block-group integration.
- Mount, allocation, writeback, compressed/uncompressed bio submission, ordered extents, device replace, relocation, sysfs/stat reporting, and reclaim code call the declared zoned operations.
- `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` exposes `btrfs_load_block_group_by_raid_type()` and `struct zone_info` for focused zoned block-group tests.
- Inline lock helpers coordinate with `fs_info->zoned_meta_io_lock` and `fs_info->zoned_data_reloc_io_lock`.

## Risks
- Stub return values must match non-zoned expectations; a wrong default could hide unsupported zoned operation attempts or fail regular filesystems.
- Bitmap helpers assume `pos >> zone_size_shift` is within the allocated bitmap range; callers must validate physical addresses and alignment.
- `btrfs_check_device_zone_type()` has asymmetric policy: zoned filesystems can include regular devices through emulation, but non-zoned filesystems cannot include zoned block devices.
- Metadata and relocation lock helpers are conditional on `btrfs_is_zoned()`, so callers must still hold the right higher-level locks for non-zoned state they access.
- `btrfs_zoned_bg_is_full()` asserts zoned mode and should not be used on regular block groups.

## Test/Build Signals
- Build coverage should include both `CONFIG_BLK_DEV_ZONED=y` and disabled configurations to verify declarations and stubs.
- Sanity-test builds should compile the extra block-group loader test hook.
- Runtime tests should cover sequential/empty bitmap helpers, regular-device emulation acceptance, zoned-device rejection in non-zoned mode, zone-reset alignment checks, metadata lock helpers, data relocation locks, and full block-group detection.
