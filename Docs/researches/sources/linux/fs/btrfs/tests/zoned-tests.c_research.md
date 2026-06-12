# Research: sources/linux/fs/btrfs/tests/zoned-tests.c

## Purpose

This file implements Btrfs zoned-mode self-tests for deriving a block group's allocation offset from per-zone write pointer state. It drives `btrfs_load_block_group_by_raid_type()` across SINGLE, DUP, RAID1, RAID0, and RAID10 cases, including sequential zones, conventional zones, missing devices, degraded mounts, partial stripes, and invalid write pointer layouts.

## Important APIs/Data Structures

- `btrfs_test_zoned()` is the public self-test entry point. It allocates dummy `fs_info`, iterates `load_zone_info_tests[]`, and reports the description of the first failing vector.
- `test_load_zone_info()` builds a dummy block group, chunk map, zone info array, and active-zone bitmap for one test vector, then compares the function result and computed `bg->alloc_offset` against expectations.
- `struct load_zone_info_test_vector` describes the RAID profile, stripe count, per-stripe allocation offsets, last allocation position, block-group length, degraded flag, expected result, expected allocation offset, and human-readable description.
- `struct zone_info` locally models the fields consumed by `btrfs_load_block_group_by_raid_type()`: physical address, capacity, and allocation offset.
- Sentinel values `WP_MISSING_DEV` and `WP_CONVENTIONAL` represent missing devices and conventional zones; `ZONE_SIZE` and `HALF_STRIPE_LEN` define common geometry for the table.

## Control Flow

- `btrfs_test_zoned()` prints that error messages are expected, allocates a dummy filesystem with page-sized sectors/nodes, and calls `test_load_zone_info()` for each table entry.
- `test_load_zone_info()` allocates a dummy block group sized by the vector, creates a `btrfs_chunk_map` for the specified stripe count, allocates local zone state and active bitmap, and marks zones active when their synthetic allocation offset is inside the zone.
- It sets `map->type`, `map->num_stripes`, and RAID10 `sub_stripes`, toggles the `DEGRADED` mount option from the vector, and calls `btrfs_load_block_group_by_raid_type()`.
- The function checks the returned errno first. On success it validates `bg->alloc_offset` against the table's expected logical allocation position.
- The test matrix covers matching mirrors, sequential/conventional combinations with `last_alloc`, missing device behavior under degraded mode, RAID0/RAID10 stripe order, far-distance errors, and too many partial writes.

## Dependencies

- The file includes Btrfs self-test, space-info, volumes, and zoned headers, plus kernel cleanup and size helpers.
- It depends on dummy allocation helpers such as `btrfs_alloc_dummy_fs_info()`, `btrfs_alloc_dummy_block_group()`, `btrfs_alloc_chunk_map()`, and their cleanup attributes.
- It depends on bitmap allocation/manipulation and mount option helpers `btrfs_set_opt()` and `btrfs_clear_opt()`.
- The core behavior under test is implemented outside this file in `btrfs_load_block_group_by_raid_type()`.

## Integration Points

- This is a table-driven unit test for zoned block-group loading, normally reached through the Btrfs self-test harness.
- The vector fields approximate inputs produced by chunk mapping and zone probing during mount or block-group load.
- The degraded flag integrates with mount option state to exercise policy differences for missing mirror devices.
- Conventional-zone cases integrate with `last_alloc` handling, where the block group's allocation offset may need to be recovered from prior metadata rather than a sequential-zone write pointer alone.

## Risks

- The table uses a local `struct zone_info` with the fields required by the zoned loader; if the production loader's assumptions expand, the synthetic model may need updates.
- Error-path tests intentionally expect `-EIO` and may print alarming messages during a passing test run.
- The `active` bitmap allocation check currently repeats `if (!zone_info)` after `bitmap_zalloc()` instead of checking `active`, so an active-bitmap allocation failure would not be reported by the intended branch.
- Coverage is focused on allocation-offset reconstruction, not real device zone reporting, reset behavior, or write I/O ordering.

## Test/Build Signals

- Build signal: the file requires zoned Btrfs code, cleanup attributes, dummy block group helpers, and chunk-map helpers.
- Runtime success signal: `btrfs_test_zoned()` returns 0 after every vector's return code and allocation offset match expected values.
- Runtime failure signals include unexpected return value, unexpected `alloc_offset`, allocation failures, or a named vector failure from `btrfs_test_zoned()`.
- Coverage signal: the test table exercises valid and invalid write pointer layouts across mirrored, striped, and mirrored-striped profiles.
