# Research: sources/linux/fs/ext2/balloc.c

## Purpose
This file implements ext2 data-block allocation, deallocation, group descriptor access, block bitmap validation, reservation windows, free-block accounting, and backup-super/group-descriptor placement helpers.

## Important APIs/Data Structures
- `ext2_get_group_desc()` returns an in-memory group descriptor and optionally its buffer head.
- `ext2_new_blocks()` allocates one or more filesystem blocks near a goal, updates quota/free counters, and honors optional reservation windows.
- `ext2_free_blocks()` frees a contiguous block range, validates it is not metadata, updates bitmaps, group descriptors, percpu counters, quota, and inode dirty state.
- Reservation structures from `ext2.h` (`ext2_block_alloc_info`, `ext2_reserve_window_node`, `ext2_reserve_window`) are organized in a per-superblock red-black tree.
- `ext2_data_block_valid()`, `ext2_count_free_blocks()`, `ext2_bg_has_super()`, and `ext2_bg_num_gdb()` expose validation/counting/layout helpers to the rest of ext2.

## Control Flow
Allocation begins with quota reservation in `ext2_new_blocks()`, then validates reserved-block availability for non-privileged callers. The goal block is converted to a group and group-relative target. The allocator tries the goal group first, reading and validating its block bitmap, then calls `ext2_try_to_allocate_with_rsv()` to allocate inside an existing or newly allocated reservation window. If that fails, it scans other groups, skips empty or reservation-poor groups, and finally retries without reservations before returning `-ENOSPC`.

Reservation allocation searches the red-black tree for a non-overlapping window near the goal, checks the block bitmap for an actual free bit inside the proposed window, and grows future reservation sizes based on hit rate. Final allocation marks bitmap bits atomically under the group lock and can return fewer blocks than requested.

Freeing validates the input range, splits ranges that cross block group boundaries, rejects freeing bitmap or inode-table blocks, clears bitmap bits atomically, dirties and syncs bitmaps when required, adjusts group and global counters, frees quota, and marks the inode dirty.

## Dependencies
The file depends on `ext2.h`, quota operations, credentials/capabilities, slab allocation, scheduler definitions, and buffer-head I/O. It uses group locks from `blockgroup_lock`, percpu counters in `ext2_sb_info`, and mount options such as `RESERVATION`.

## Integration Points
- `inode.c` calls `ext2_new_blocks()` to allocate data and indirect blocks and `ext2_free_blocks()` during truncate/eviction cleanup.
- `ioctl.c` can initialize and tune per-inode reservation windows through `ext2_init_block_alloc_info()`.
- `file.c` discards reservations on last writer close.
- `ialloc.c` and mount code use group descriptor/count helpers.
- Superblock feature helpers for sparse superblocks inform filesystem layout calculations elsewhere.

## Risks
- Bitmap validation is critical because allocator corruption can allocate metadata blocks or free blocks outside the data zone.
- Reservation-window tree operations require correct locking; overlapping windows trigger debug assertions and would harm allocation correctness.
- Approximate percpu counters and group descriptors can diverge under corruption or races; the allocator must handle stale counts by retrying and scanning other groups.
- Error paths after partial allocation must undo quota when no allocation occurred and avoid leaking bitmap buffer heads.
- Reserved block enforcement depends on capabilities, reserved uid/gid, and group membership checks.

## Test/Build Signals
- Allocation tests should cover goal-hit allocation, near-goal fallback, multi-block allocation, reservation-enabled and disabled mounts, reservation exhaustion retry, and `EXT2_ALLOC_NORESERVE`.
- Freeing tests should cover group-boundary splits, metadata-zone rejection, double-free detection, synchronous mount behavior, and quota accounting.
- Corruption tests should inject invalid block bitmaps and group descriptors and expect `ext2_error()` paths rather than silent allocation.
- Debug builds with `EXT2FS_DEBUG` add free-block bitmap recounting and reservation tree validation signals.
