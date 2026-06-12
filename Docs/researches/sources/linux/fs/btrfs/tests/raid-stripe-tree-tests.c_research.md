# Research: sources/linux/fs/btrfs/tests/raid-stripe-tree-tests.c

## Purpose

This file implements Btrfs self-tests for RAID stripe tree extent creation, update, lookup, and deletion. It uses a dummy RAID1 stripe tree with two dummy devices and validates that `btrfs_insert_one_raid_extent()`, `btrfs_get_raid_extent_offset()`, and `btrfs_delete_raid_extent()` preserve logical-to-physical stripe mappings across whole-item deletes, front/tail truncation, hole punching, and overwrite updates.

## Important APIs/Data Structures

- `btrfs_test_raid_stripe_tree()` is the public entry point. It iterates a static array of test functions and runs each in a fresh dummy filesystem.
- `run_test()` creates a dummy `fs_info`, installs a dummy stripe root, enables the `BTRFS_FEATURE_INCOMPAT_RAID_STRIPE_TREE` superblock flag, creates an empty root node, allocates two dummy devices, initializes a dummy transaction, and invokes one scenario.
- The scenario functions are `test_simple_create_delete()`, `test_create_update_delete()`, `test_tail_delete()`, `test_front_delete()`, `test_front_delete_prev_item()`, `test_punch_hole()`, `test_punch_hole_3extents()`, and `test_delete_two_extents()`.
- `btrfs_device_by_devid()` is a local device lookup helper over `fs_devices->devices`.
- Important structures include `struct btrfs_trans_handle`, `struct btrfs_fs_info`, `struct btrfs_root`, `struct btrfs_io_context`, `struct btrfs_io_stripe`, and `struct btrfs_device`.

## Control Flow

- Each test allocates a `btrfs_io_context`, fills `bioc->map_type`, `bioc->logical`, `bioc->size`, and per-device stripe physical addresses, inserts one or more RAID extents, then verifies mappings through `btrfs_get_raid_extent_offset()`.
- Simple create/delete checks a single 64 KiB RAID1 extent at logical 1 MiB, with device 0 at the same physical offset and device 1 shifted by 1 GiB.
- Create/update/delete inserts an extent, reinserts the same logical range with new physical addresses, and checks that lookup observes the updated physical offset.
- Tail and front delete scenarios remove either the ending or beginning of a stripe extent and verify the remaining item length, physical offset, and hole absence.
- `test_front_delete_prev_item()` deletes a range spanning two adjacent items and validates that the first item is truncated, the second item moves forward, and the removed range returns `-ENODATA`.
- Hole punching scenarios delete a middle range from one or more extents and verify both retained sides plus absent middle ranges.
- `test_delete_two_extents()` deletes two full adjacent extents while preserving a third extent, then cleans up the remaining mapping.

## Dependencies

- The file includes Btrfs internal fs, disk I/O, transaction, volume, RAID stripe tree, and self-test headers.
- It depends on dummy allocation helpers for fs info, roots, extent buffers, and devices.
- Core APIs under test are `alloc_btrfs_io_context()`, `btrfs_put_bioc()`, `btrfs_insert_one_raid_extent()`, `btrfs_get_raid_extent_offset()`, and `btrfs_delete_raid_extent()`.
- Size constants from `<linux/sizes.h>` and Btrfs profile constants define fixed logical/physical ranges and the RAID1 map type.

## Integration Points

- This file integrates with the Btrfs self-test runner through `btrfs_test_raid_stripe_tree()`.
- It tests the RAID stripe tree as a metadata tree by assigning `fs_info->stripe_root` and `fs_info->tree_root` to the dummy root and enabling the RAID stripe tree incompat feature.
- The tests model the volume layer's I/O mapping context by populating `struct btrfs_io_context` and `struct btrfs_io_stripe` entries directly.
- The lookup assertions integrate with the read-side mapping path by checking returned physical offsets and adjusted logical lengths.

## Risks

- The test environment is intentionally synthetic: it does not run full transaction commit, device I/O, or allocator behavior.
- Most scenarios hard-code two-device RAID1. Changes to RAID stripe tree support for other profiles would need separate coverage.
- Cleanup often depends on successful intermediate state; a failure before deleting inserted extents can leave the dummy tree dirty, although the whole dummy fs is freed afterward.
- The repeated manual stripe setup in each scenario is verbose and could hide inconsistencies if device ID or physical-offset assumptions change.

## Test/Build Signals

- Build signal: this file requires the RAID stripe tree feature code and dummy Btrfs test helpers to compile together.
- Runtime success signal: `btrfs_test_raid_stripe_tree()` returns 0 after all functions in `tests[]` pass.
- Runtime failure signals identify the scenario pointer through `test_err("test-case %ps failed...")` and local messages for insert, lookup, delete, physical offset, length, or expected `-ENODATA` failures.
- Coverage signal: the suite covers create, update, whole delete, front/tail trim, hole punch, multi-item spanning deletes, and adjacent extent preservation.
