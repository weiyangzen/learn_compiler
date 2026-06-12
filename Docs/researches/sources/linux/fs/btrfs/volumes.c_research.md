# Research: sources/linux/fs/btrfs/volumes.c

## Purpose

`sources/linux/fs/btrfs/volumes.c` is the central Btrfs volume, device, chunk, and logical-to-physical mapping implementation. It manages the in-memory registry of discovered filesystems and devices, opens and closes block devices at mount and unmount time, adds/removes/grows/shrinks devices, handles seeding and sprouting filesystems, maintains chunk maps, allocates and removes chunks, runs balance relocation, maps logical I/O to physical stripes, tracks device statistics, and validates device/chunk metadata at mount.

The file bridges several persistent Btrfs trees and runtime state:

- The chunk tree stores `BTRFS_DEV_ITEM_KEY` and `BTRFS_CHUNK_ITEM_KEY` items.
- The device tree stores `BTRFS_DEV_EXTENT_KEY` and persistent device statistics.
- The superblock stores system chunks and global device/size counters.
- Runtime structures such as `btrfs_fs_devices`, `btrfs_device`, `btrfs_chunk_map`, and `btrfs_io_context` are built from, and later persisted back to, those on-disk records.

## Important APIs and Data Structures

The global RAID descriptor table `btrfs_raid_array[]` defines per-profile behavior: minimum and maximum devices, stripes per device, copy count, parity count, tolerated failures, allocation increments, printable names, block-group flags, and minimum-device error codes. Helper APIs such as `btrfs_bg_flags_to_raid_index()`, `btrfs_bg_type_to_raid_name()`, `btrfs_nr_parity_stripes()`, `btrfs_bg_type_to_factor()`, and `btrfs_describe_block_groups()` convert between block-group flags, table indices, text, and profile characteristics.

`struct btrfs_fs_devices` is the per-filesystem device set. This file allocates and frees it with `alloc_fs_devices()` and `free_fs_devices()`, links it into the global `fs_uuids` list, tracks seed device sets through `seed_list`, and maintains counters such as `num_devices`, `open_devices`, `rw_devices`, `missing_devices`, `total_devices`, `total_rw_bytes`, and per-profile availability.

`struct btrfs_device` represents one Btrfs device. This file allocates it in `btrfs_alloc_device()`, frees it in `btrfs_free_device()`, opens/closes its block device through `btrfs_open_one_device()`, `btrfs_close_bdev()`, and `btrfs_close_one_device()`, and updates fields including `devid`, `uuid`, `name`, `devt`, `bdev`, `bdev_file`, `total_bytes`, `disk_total_bytes`, `bytes_used`, `generation`, `zone_info`, and `dev_state` bits.

`struct btrfs_chunk_map` is the runtime mapping from a logical chunk range to physical device stripes. Key APIs include `btrfs_alloc_chunk_map()`, `btrfs_add_chunk_map()`, `btrfs_remove_chunk_map()`, `btrfs_find_chunk_map()`, `btrfs_get_chunk_map()`, `btrfs_mapping_tree_free()`, and `btrfs_calc_stripe_length()`. The mapping tree is an rb-tree protected by `fs_info->mapping_tree_lock`.

`struct btrfs_io_geometry` is a local helper carrying stripe index, stripe number, mirror number, stripe offset, RAID56 full-stripe start, max tolerated errors, requested map operation, and raid-stripe-tree state while `btrfs_map_block()` computes physical I/O stripes.

`struct btrfs_io_context` carries mapped stripes for I/O. It is allocated by `alloc_btrfs_io_context()`, reference-counted by `btrfs_get_bioc()` and `btrfs_put_bioc()`, and populated by `btrfs_map_block()` for normal reads/writes, mirrored reads, RAID56 full-stripe operations, device replace duplication, discard mapping, and repair writes.

`struct alloc_chunk_ctl` is a local chunk-allocation control block. It combines profile parameters from `btrfs_raid_array[]`, allocation limits, stripe sizing, selected device count, computed chunk size, and target `btrfs_space_info`. It drives `btrfs_create_chunk()` and the lower-level `create_chunk()` flow.

Balance state uses `struct btrfs_balance_control`, `struct btrfs_balance_args`, on-disk `struct btrfs_balance_item`, and local `struct remap_chunk_info`. APIs such as `btrfs_balance()`, `btrfs_recover_balance()`, `btrfs_resume_balance_async()`, `btrfs_pause_balance()`, and `btrfs_cancel_balance()` coordinate balance lifecycle, filters, persistence, and relocation.

## Control Flow

Device discovery starts with `btrfs_scan_one_device()`. It opens a path read-only, reads the primary superblock via `btrfs_read_disk_super()`, optionally skips registration for single non-seed devices, and calls `device_list_add()` to associate the path with a `btrfs_fs_devices` entry. `device_list_add()` handles fsid/metadata_uuid matching, temp fsids for same-fsid different single-device mounts, stale-device cleanup, duplicate path detection, generation ordering, path replacement, and missing-device state clearing.

Mount-time opening uses `btrfs_open_devices()`, which sorts devices by devid and calls `open_fs_devices()`. That routine opens each registered device, verifies devid and UUID against the superblock, sets writeability, captures discard/rotational traits, updates open/rw counters, initializes read policy, and records the latest-generation device. Later, `btrfs_read_sys_array()` loads system chunks from the superblock, and `btrfs_read_chunk_tree()` reads chunk-tree device items first and chunk items second, creating missing devices in degraded mode where allowed and building the runtime mapping tree with `read_one_chunk()`.

Device add is handled by `btrfs_init_new_device()`. It opens the new block device writable, checks zone compatibility and size, rejects duplicates, allocates a `btrfs_device`, initializes sizes and state, optionally sprouts from a seed filesystem, links the device into the mounted device lists under `device_list_mutex` and `chunk_mutex`, updates superblock counters and free chunk space, creates a sysfs entry, inserts the device item with `btrfs_add_dev_item()`, commits the transaction, relocates system chunks for seeding, and notifies userspace through mtime updates and stale-device forgetting.

Device remove uses `btrfs_rm_device()`. It rejects unsupported extent-tree-v2 removal, checks RAID minimum-device constraints, locates the target by lookup arguments, blocks removal if pinned by swapfile or if it is the replace target or only writable device, removes the device from the allocation list, shrinks it to zero with `btrfs_shrink_device()`, removes its device item, detaches it from device lists, updates superblock device count, scratches old superblocks on writable devices, returns the block-device file to the caller for final release, and frees private seed device sets if emptied.

Device resize is split between `btrfs_grow_device()` and `btrfs_shrink_device()`. Growth updates total bytes, free chunk space, per-profile availability, post-commit size tracking, and on-disk device items. Shrink first reduces runtime capacity, commits pending chunk allocations if they intersect the truncated range, repeatedly relocates all device extents beyond the new size with `btrfs_relocate_chunk()`, then updates disk size, superblock total bytes, and device item. On error it restores runtime size and free-space accounting.

Chunk allocation starts at `btrfs_create_chunk()`, which validates the profile, computes the next logical chunk start, initializes `alloc_chunk_ctl`, gathers usable device holes with `gather_device_info()` and `find_free_dev_extent()`, chooses stripe and chunk sizes using regular or zoned policy, and calls `create_chunk()`. The created chunk map is inserted into the mapping tree, device `bytes_used` and transaction post-commit lists are updated, a block group is made, free chunk space is reduced, and profile incompat flags are set as needed. `btrfs_chunk_alloc_add_chunk_item()` later persists the chunk item, related device items, system chunk array entries, and stripe records.

Chunk removal flows through `btrfs_remove_chunk()`. It gets the map, removes device extent items with `btrfs_remove_dev_extents()`, reserves system metadata under `chunk_mutex`, deletes chunk-tree items and superblock system chunks, retries after allocating a system chunk on selected `-ENOSPC` cases, updates per-profile availability, releases reserved chunk metadata, and removes the block group.

Balance and relocation are centered on `btrfs_balance()` and `__btrfs_balance()`. Public setup validates mixed-profile requirements, conversion targets, redundancy reduction, and metadata-vs-data failure tolerance. It persists a balance item, marks the exclusive operation running, then iterates chunk items backward. The worker applies filters from `should_balance_chunk()`, optionally reserves an empty data chunk, relocates selected chunks through `btrfs_relocate_chunk()`, counts or applies limits in two passes, handles remap-tree chunks separately, tracks ENOSPC, and cleans up or pauses state. Recovery and resume reload the balance item and restart work asynchronously.

Logical I/O mapping is implemented by `btrfs_map_block()`. It locates the chunk map, handles remapped block groups, computes max length to stripe/full-stripe boundaries, selects profile-specific geometry through helpers for RAID0, RAID1/1C3/1C4, DUP, RAID10, RAID5/6, and single, optionally uses a stack `btrfs_io_stripe` for single-device mappings, otherwise allocates a `btrfs_io_context`, fills stripes, clones write stripes during device replace, and returns mirror and error-tolerance metadata. Related APIs include `btrfs_map_discard()` for discard stripe generation and `btrfs_map_repair_block()` for single-device repair writes.

Mount-time and runtime validation includes `btrfs_check_rw_degradable()`, `btrfs_verify_dev_extents()`, `verify_one_dev_extent()`, `verify_chunk_dev_extent_mapping()`, and `btrfs_verify_dev_items()`. These verify missing-device tolerance, dev-extent to chunk consistency, overlap and boundary checks, zoned alignment, and that registered devices have corresponding chunk-tree device items.

## Dependencies

This file depends on Linux kernel block-device, page-cache, locking, RCU, kthread, path lookup, list sorting, memory allocation, and UUID APIs through headers such as `linux/sched.h`, `linux/slab.h`, `linux/kthread.h`, `linux/semaphore.h`, `linux/uuid.h`, `linux/list_sort.h`, and `linux/namei.h`.

Its local Btrfs dependencies are broad. It calls into disk I/O and superblock helpers (`disk-io.h`, `super.h`), extent and block-group management (`extent-tree.h`, `block-group.h`, `space-info.h`), transaction handling (`transaction.h`), device replacement (`dev-replace.h`), RAID56 support (`raid56.h`), sysfs exposure (`sysfs.h`), tree accessors and checkers (`accessors.h`, `tree-checker.h`), zoned support (`zoned.h`), discard (`discard.h`), relocation (`relocation.h`), scrub (`scrub.h`), uuid tree and ioctl support (`uuid-tree.h`, `ioctl.h`), filesystem-wide state (`fs.h`), and raid stripe tree support (`raid-stripe-tree.h`).

The file assumes established lock ordering documented near the top: `uuid_mutex`, then `device_list_mutex`, then `chunk_mutex`, and separately `balance_mutex` under `uuid_mutex`. It also uses `reclaim_bgs_lock`, `dev_replace.rwsem`, `mapping_tree_lock`, `balance_lock`, `profiles_lock`, `super_lock`, `remap_mutex`, and RCU protection for device names and lists.

## Integration Points

Mount integration includes device scan/registration, open/close lifecycle, superblock reads, system chunk loading, chunk tree loading, degraded mount handling, seed device opening, device item verification, dev extent verification, late device initialization, and device stats initialization.

Transaction integration appears in device add/remove/grow/shrink, chunk allocation and removal, balance item persistence, device stats persistence, and post-commit device size updates. `btrfs_commit_device_sizes()` is explicitly called during transaction commit to finalize delayed size/usage fields after superblock writes are safe.

Space-management integration includes `btrfs_update_per_profile_avail()`, chunk creation/removal, `free_chunk_space` accounting, `btrfs_clear_space_info_full()`, metadata/system chunk reservation, block group creation/removal, relocation, and ENOSPC recovery paths.

I/O integration is through `btrfs_map_block()`, `btrfs_num_copies()`, `btrfs_full_stripe_len()`, `btrfs_chunk_writeable()`, `btrfs_map_discard()`, and `btrfs_map_repair_block()`. These functions are expected by read, write, scrub, repair, discard, and RAID56 code to translate logical addresses into device/physical locations with mirror and error-tolerance details.

Device-management ioctl integration is visible through `btrfs_get_dev_args_from_path()`, `btrfs_put_dev_args_from_path()`, `btrfs_find_device_by_devspec()`, `btrfs_init_new_device()`, `btrfs_rm_device()`, `btrfs_grow_device()`, `btrfs_shrink_device()`, `btrfs_get_dev_stats()`, and balance pause/cancel/resume APIs.

Device replacement integrates through source/target removal helpers, replace-target destruction, mapping write duplication, avoidance of source-device reads where configured, and lock coupling with `device_list_mutex` and `chunk_mutex`.

Zoned-filesystem integration affects device hole checks, chunk sizing, superblock scratching, system chunk relocation after sprouting, dev extent verification alignment, discard zone reset after relocation, and `btrfs_repair_one_zone()` background relocation repair.

## Risks

The highest-risk area is lock ordering. The file explicitly documents lock nesting because device operations, chunk allocation/removal, balance, device replacement, transaction commit, scrub, discard, and mount can interact. Violating the `uuid_mutex`/`device_list_mutex`/`chunk_mutex` ordering or calling btree-modifying code while holding the wrong mutex can deadlock, especially because chunk allocation may COW metadata and recursively need allocation.

Runtime and on-disk accounting must stay synchronized. Device `bytes_used`, `total_bytes`, `disk_total_bytes`, `fs_devices->total_rw_bytes`, `free_chunk_space`, superblock total bytes, superblock device count, device items, dev extents, chunk items, and system chunk arrays are updated across multiple phases. Errors between runtime updates and transaction commits require careful undo paths.

Chunk mapping math is profile-specific and sensitive to off-by-one and overflow mistakes. RAID0/10 stripe selection, RAID56 full-stripe rotation, DUP mirror selection, mirror numbering, and read-policy selection directly determine where data is read or written. Wrong stripe math can corrupt data or make repair target the wrong physical location.

Device replacement is concurrency-sensitive. Mapping must duplicate writes to the target while avoiding unnecessary cloning for block groups already marked to copy, and it must hold `dev_replace.rwsem` long enough to prevent commit-time replacement from changing device identities underneath the mapping operation.

Seed/sprout handling mutates fsids, moves device lists, and keeps private seed copies. The code relies on `uuid_mutex`, `device_list_mutex`, and careful list splicing to keep global scan state, mounted sprout state, and private seed state coherent.

Missing or stale devices are intentionally tolerated in degraded paths but rejected otherwise. Incorrect handling could either fail valid degraded mounts or accept unsafe mounts with more missing stripes than a profile tolerates.

Zoned support imposes stricter alignment and allocation rules. Regular-device assumptions about arbitrary holes, superblock scratching, or discard are not valid for zoned devices, so the zoned branches are important for correctness.

The file has several corruption/logic assertions and transaction abort paths. Functions such as `btrfs_free_chunk()`, `btrfs_remove_chunk()`, `read_one_chunk()`, and dev extent verification use `-EUCLEAN`, aborts, warnings, or `BUG_ON()` for invariants that, if hit, indicate serious metadata inconsistency or internal logic errors.

## Test and Build Signals

This source is part of the Btrfs kernel filesystem implementation and is compiled through the Btrfs fs build. The nearby `sources/linux/fs/btrfs/Makefile` is the local build integration signal for `fs/btrfs` objects, while `sources/linux/fs/btrfs/Kconfig` controls whether Btrfs and optional experimental features such as alternative read policies are compiled.

The file includes test-exported APIs marked with `EXPORT_FOR_TESTS`, notably `btrfs_add_chunk_map()`, `btrfs_alloc_chunk_map()`, and `alloc_btrfs_io_context()`. The nearby `sources/linux/fs/btrfs/tests/btrfs-tests.c` and `sources/linux/fs/btrfs/tests/btrfs-tests.h` indicate in-kernel Btrfs test support can exercise selected internals.

Build-time feature gates affect coverage. `CONFIG_BTRFS_EXPERIMENTAL` enables read policies such as round-robin and preferred devid, while `BITS_PER_LONG == 32` enables metadata chunk limit checks. Zoned, RAID56, RAID1C3/RAID1C4, metadata UUID, extent tree v2, and raid stripe tree paths depend on filesystem feature flags and runtime mount/device state.

Runtime signals include Btrfs info/warn/error messages for scan registration, duplicate devices, missing devices, balance start/pause/cancel/end, ENOSPC during balance, device statistics, superblock/device-count mismatches, chunk/dev extent verification failures, and zoned repair relocation.

Useful focused test scenarios for this file include multi-device mount and scan, duplicate device path replacement, degraded mount with missing devices, seed-to-sprout add, device add/remove/grow/shrink, balance with filters and resume/cancel, RAID0/1/10/5/6 logical mapping, device replace write duplication, discard mapping, dev stats reset/persist, zoned chunk allocation, and mount-time chunk/dev extent verification.
