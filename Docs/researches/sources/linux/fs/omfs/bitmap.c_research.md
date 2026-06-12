# Research: sources/linux/fs/omfs/bitmap.c

## Purpose
This file manages OMFS free-space bitmaps. It counts free blocks, allocates individual blocks or contiguous ranges, and clears allocated ranges when files or inodes are released.

## Important APIs and Data Structures
- `omfs_count_free()` counts clear bits across the in-memory bitmap array.
- `omfs_allocate_block()` attempts to allocate exactly one filesystem block/cluster number.
- `omfs_allocate_range()` searches for a zero-bit run satisfying a minimum and maximum request and marks it allocated.
- `omfs_clear_range()` clears a run of bits to free blocks.
- `count_run()` scans zero-bit runs across multiple bitmap buffers.
- `set_run()` updates both the in-memory `s_imap` bitmap and the on-disk bitmap block.
- Uses `struct omfs_sb_info` fields `s_imap`, `s_imap_size`, `s_bitmap_ino`, and `s_bitmap_lock`.

## Control Flow
- Allocation and free operations take `s_bitmap_lock` before examining or changing bitmap state.
- `omfs_allocate_block()` computes the bitmap page and bit from the requested block, tests and sets the bit in memory, and mirrors the change to disk if an on-disk bitmap exists.
- `omfs_allocate_range()` scans each bitmap page for a zero bit, uses `count_run()` to see how long the free range is, and uses `set_run()` to commit the selected range.
- `omfs_clear_range()` computes the bitmap page and offset, then delegates to `set_run()` with `set = 0`.
- `set_run()` handles ranges that cross bitmap-block boundaries by dirtying and releasing the current buffer before reading the next bitmap block.

## Dependencies
- Linux bitmap helpers such as `bitmap_weight()`, `find_next_bit()`, `find_next_zero_bit()`, `set_bit()`, and `clear_bit()`.
- Buffer-head I/O through `sb_bread()`, `mark_buffer_dirty()`, and `brelse()`.
- `do_div()` for splitting a 64-bit block number into map index and bit offset.
- OMFS helpers from `omfs.h`, especially `OMFS_SB()` and `clus_to_blk()`.

## Integration Points
- `inode.c` initializes `s_imap` from disk through `omfs_get_imap()` and reports free space through `omfs_count_free()`.
- `inode.c` uses `omfs_allocate_range()` for new inodes and `omfs_clear_range()` during eviction.
- `file.c` uses `omfs_allocate_block()`, `omfs_allocate_range()`, and `omfs_clear_range()` while growing or shrinking extents.

## Risks
- `omfs_allocate_block()` sets the in-memory bit before reading/updating the on-disk bitmap; if the disk read fails, it returns failure but leaves memory marked allocated for the mounted lifetime.
- `set_run()` assumes the requested count does not exceed the available bitmap array bounds once the initial map is valid.
- `omfs_clear_range()` returns success if the starting map is beyond the bitmap, which avoids crashes but can hide corrupt extent data.
- Bitmap updates are dirty-buffer based and not journaled, so crash consistency depends on normal buffer writeback.

## Test and Build Signals
- Build requires `CONFIG_OMFS_FS` with buffer-head support.
- Allocation tests should cover one-block allocation, range allocation with minimum less than maximum, cross-bitmap-block runs, no-space failure, and freeing ranges.
- Mount/statfs testing should verify `omfs_count_free()` changes after create/write/delete cycles.
