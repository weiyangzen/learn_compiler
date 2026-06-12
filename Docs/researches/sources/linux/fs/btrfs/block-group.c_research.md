# Research: sources/linux/fs/btrfs/block-group.c

## Purpose

`block-group.c` implements the runtime lifecycle of Btrfs block groups: discovering them at mount, indexing them by logical address, caching their free space, accounting reservations and used bytes, creating new chunks/block groups, making block groups read-only for scrub/relocation/removal, reclaiming low-use groups, deleting empty groups, and tearing everything down at unmount. It is the implementation behind the block group API declared in `block-group.h`.

The file also bridges block groups to chunk mappings, device extents, free-space cache/tree state, discard, zoned allocation state, delayed-reference reservations, transaction dirty block group writeback, and allocation profile selection.

## Important APIs and Data Structures

- `btrfs_get_alloc_profile()` merges requested data/metadata/system flags with `fs_info->avail_*_alloc_bits`, then reduces the extended profile to a usable chunk profile, accounting for balance/restripe targets and currently writable devices.
- `btrfs_lookup_block_group()`, `btrfs_lookup_first_block_group()`, and `btrfs_next_block_group()` search `fs_info->block_group_cache_tree` and return refcounted `struct btrfs_block_group` objects.
- `btrfs_get_block_group()` and `btrfs_put_block_group()` manage block group lifetime. Final put validates accounting, removes pending discard state if necessary, frees free-space control, physical maps, and the block group object.
- `btrfs_cache_block_group()` starts or waits for asynchronous free-space caching through `struct btrfs_caching_control`.
- `btrfs_read_block_groups()` loads block group items from the block group root or extent root at mount, validates chunk-to-block-group mappings, initializes space infos, and initializes global block reserves.
- `btrfs_make_block_group()` creates a new in-memory block group during chunk allocation phase 1 and links it to `trans->new_bgs`.
- `btrfs_create_pending_block_groups()` completes chunk allocation phase 2 by inserting block group items, chunk items if needed, device extents, and free-space-tree entries.
- `btrfs_update_block_group()` moves allocation/freeing through block group and `space_info` counters and marks block groups dirty for transaction writeback.
- `btrfs_add_reserved_bytes()` and `btrfs_free_reserved_bytes()` account extent reservations before they become used extents or are cancelled.
- `btrfs_chunk_alloc()`, `btrfs_force_chunk_alloc()`, `check_system_chunk()`, and `btrfs_reserve_chunk_metadata()` coordinate data/metadata/system chunk allocation and system metadata reservation.
- `btrfs_remove_block_group()`, `btrfs_delete_unused_bgs()`, and `btrfs_reclaim_block_groups()` implement deletion and relocation-driven reclaim paths.
- `btrfs_inc_block_group_ro()` and `btrfs_dec_block_group_ro()` transition block groups into and out of read-only allocation state.
- `btrfs_freeze_block_group()` and `btrfs_unfreeze_block_group()` defer chunk-map removal while trim/scrub users may still reference a removed block group.
- Size-class helpers (`btrfs_calc_block_group_size_class()`, `btrfs_use_block_group_size_class()`, `btrfs_block_group_should_use_size_class()`) reduce data block group fragmentation by keeping allocation sizes grouped.

Important local state comes from `struct btrfs_block_group`: address range, flags, counters (`used`, `reserved`, `pinned`, `delalloc_bytes`, `bytes_super`, remap counters), free-space cache state, read-only count, reservation/nocow/frozen atomics, list nodes, zoned fields, and size class.

## Control Flow

Mount-time loading begins in `btrfs_read_block_groups()`. It chooses the block group root with `btrfs_block_group_root()`, handles read-only unsupported/rescue cases with `fill_dummy_bgs()`, scans block group items using `find_first_block_group()`, validates each block group against its chunk map with `read_bg_from_eb()`, and calls `read_one_block_group()`. `read_one_block_group()` allocates and initializes a block group, loads zoned info, excludes superblock mirror stripes, pre-populates free space for empty groups, inserts the group into the rb-tree, attaches it to its `space_info`, updates available allocation bits, and queues unused groups or marks unwriteable chunks read-only.

Free-space caching is launched by `btrfs_cache_block_group()`. It installs a `btrfs_caching_control`, links it on `fs_info->caching_block_groups`, takes a block group reference, and queues `caching_thread()`. The worker optionally samples extent items to infer a size class, attempts to load v1 space cache, then loads v2 free-space tree or scans the extent tree with `load_extent_tree_free()`. Progress wakeups are driven by `caching_ctl->progress`; completion stores `BTRFS_CACHE_FINISHED` or `BTRFS_CACHE_ERROR`, clears excluded extents, wakes waiters, and drops references.

Chunk creation is split into two phases. `btrfs_chunk_alloc()` checks whether allocation is needed, serializes with `space_info->chunk_alloc` and `fs_info->chunk_mutex`, rejects direct system chunk allocation, adjusts mixed-mode and metadata-ratio behavior, and calls `do_chunk_alloc()`. `do_chunk_alloc()` reserves system space with `check_system_chunk()`, creates the chunk/block group through lower volume code, inserts the chunk item, retries with a new system chunk on specific `-ENOSPC` cases, and releases chunk metadata. Later, `btrfs_create_pending_block_groups()` drains `trans->new_bgs` and persists the block group item, chunk item, device extents, and free-space-tree state.

Allocation accounting uses two stages. `btrfs_add_reserved_bytes()` increments `cache->reserved` and `space_info->bytes_reserved`, decreases `bytes_may_use`, and may set a data size class. `btrfs_update_block_group(..., alloc=true)` converts reserved bytes into used bytes, updates super bytes used, space-info disk counters, and dirty block group lists. Freeing reverses used accounting into pinned extents, marks pinned ranges in the transaction, may enqueue unused or reclaimable groups, and dirties the block group for commit.

Dirty block group persistence is handled before and during commit. `btrfs_start_dirty_block_groups()` moves dirty groups aside, creates pending block groups, sets up optional v1 free-space cache IO with `cache_save_setup()`, writes cache files with `btrfs_write_out_cache()`, updates block group items, and runs delayed refs once before a second pass. `btrfs_write_dirty_block_groups()` repeats the process in the commit critical section, waits for cache IO, handles rare `-ENOENT` races with not-yet-finished new block groups, and drops delayed-ref block group update reservations.

Deletion starts from the unused list in `btrfs_delete_unused_bgs()`. It rejects groups that are still used, reserved, pinned, read-only for other reasons, the only group of their profile, pending discard, relying on outstanding reserved space, or with unwritten zoned metadata. Eligible groups are made read-only, optionally zone-finished/frozen, have pinned extents cleared, and are removed through `btrfs_remove_chunk()`, with trim/discard cases retaining references until transaction commit. `btrfs_remove_block_group()` then removes cache IO state, free-space inode/cache/tree entries, rb-tree and space-info links, block group item, and possibly the chunk map.

Reclaim uses `btrfs_mark_bg_to_reclaim()` to link groups below the reclaim threshold and `btrfs_reclaim_block_groups()` to sort and relocate them. `btrfs_reclaim_block_group()` makes the group read-only, relocates the chunk, records reclaim statistics, and retries or drops failures based on periodic reclaim state.

## Dependencies

This file includes and calls into Btrfs subsystems declared in the listed headers and other local headers: space accounting (`space-info.h`), disk IO, free-space cache and free-space tree, volumes/chunk mapping, transactions, reference verification, sysfs, tree log, delalloc space, discard, RAID56, zoned mode, filesystem state, accessors, and extent tree code.

It depends heavily on kernel primitives: rb-trees, linked lists, spinlocks, mutexes, rwsems, wait queues, atomics, refcounts, workqueues, transaction handles, and VFS inodes for free-space cache files.

## Integration Points

- Allocation callers use block group lookup, reservation, and `btrfs_update_block_group()` to synchronize logical extent allocation with global space accounting.
- Transaction commit calls `btrfs_create_pending_block_groups()`, `btrfs_setup_space_cache()`, `btrfs_start_dirty_block_groups()`, and `btrfs_write_dirty_block_groups()`.
- Mount and unmount call `btrfs_read_block_groups()`, `btrfs_put_block_group_cache()`, and `btrfs_free_block_groups()`.
- Balance, scrub, relocation, discard, and zoned code use read-only transitions, reclaim lists, frozen block groups, and remap/fully-remapped lists.
- Free-space-cache/tree code calls back through block group free-space insertion/removal and uses `block_group->free_space_ctl`.
- Chunk and device-tree operations integrate through `btrfs_chunk_alloc()`, `check_system_chunk()`, device extent insertion, and chunk-map validation/removal.
- `block-rsv.c` interacts through global/chunk/delayed-ref block reserves when chunk metadata and dirty block group updates are reserved or released.

## Risks

- Accounting races are high risk: `used`, `reserved`, `pinned`, `bytes_readonly`, `bytes_zone_unusable`, `bytes_may_use`, delayed-ref reservations, and super bytes must stay consistent across allocation, delayed refs, free-space cache IO, and commit.
- Read-only transitions can race with allocation, NOCOW writes, scrub, relocation, and dirty block group writeback; the code uses `groups_sem`, `ro_block_group_mutex`, atomics, and wait queues to limit these races.
- Block group removal has complex lifetime constraints. Removing the rb-tree entry, block group item, free-space entries, and chunk map in the wrong order can allow address reuse while trim/scrub still references old physical ranges.
- Chunk allocation intentionally has two phases to avoid btree deadlocks. Moving extent-tree/device-tree insertions back into phase 1 would reintroduce deadlock risk.
- Free-space cache state is best-effort but stale cache trust is dangerous, so generation/state handling and transaction abort decisions in `cache_save_setup()` matter.
- Zoned filesystems add constraints around `alloc_offset`, `zone_unusable`, `meta_write_pointer`, zone activation, and superblock stripe exclusion.
- Size-class assignment is intentionally best effort and race-aware. Incorrect forcing could reduce allocation quality or trigger `-EAGAIN` loops under pressure.

## Test/Build Signals

- Build coverage should compile with normal, zoned, RAID56, free-space-tree, and debug configurations because this file has conditional behavior for `CONFIG_BTRFS_DEBUG`, zoned filesystems, RAID profiles, and feature flags.
- Mount tests should exercise normal block group item loading, dummy block groups with rescue/read-only unsupported features, and chunk/block group mapping validation failures.
- Allocation tests should cover reservation-to-used transitions, cancelled reservations, chunk allocation phase 1/phase 2 completion, system chunk reservation, degraded profile fallback, and metadata-ratio forced allocation.
- Commit tests should cover dirty block group item updates, v1 space cache setup/writeback, free-space-tree updates, delayed-ref update reservations, and `-ENOENT` retry behavior for newly created block groups.
- Reclaim/removal tests should cover empty group deletion, async discard, sync discard, zoned reset/finish behavior, read-only block groups, scrub/trim frozen block groups, and fully remapped groups.
- Runtime signals include WARNs in final `btrfs_put_block_group()`, space-info removal checks, block group/chunk mismatch errors, cache `BTRFS_CACHE_ERROR`, transaction aborts from failed metadata updates, and ENOSPC debug dumps.
