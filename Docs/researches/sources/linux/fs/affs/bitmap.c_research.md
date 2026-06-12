# Research: sources/linux/fs/affs/bitmap.c

## Purpose
Manages AFFS allocation bitmaps: counts free blocks, allocates blocks with preallocation, frees blocks, initializes bitmap metadata at mount, and releases bitmap buffers at unmount/remount.

## Important APIs/data structures
- `struct affs_bm_info` records bitmap block number and free count.
- `affs_count_free_blocks()` sums free counters.
- `affs_alloc_block()` finds and clears a free bit, updates checksum/free counts, and preallocates adjacent bits within one word.
- `affs_free_block()` sets a bit back to free and updates checksum/free count.
- `affs_init_bitmap()` reads bitmap block lists from the root block and validates checksums.
- `affs_free_bitmap()` releases cached bitmap state.

## Control flow
Mount initialization refuses writable mounting if the root bitmap-valid flag is clear, computes bitmap geometry, reads root and extension bitmap block lists, validates checksums, counts free bits, and normalizes unused bits in the last bitmap block. Allocation first consumes per-inode preallocation, otherwise searches from a goal bitmap, scans words for a free bit, clears it and possible preallocation bits, updates checksum and delayed superblock dirty state, and returns the block. Freeing computes bitmap index/bit from the block number, reads/caches the relevant bitmap block, rejects double-free, sets the bit, adjusts checksum, and increments the free counter.

## Dependencies
Depends on `affs.h` superblock/inode state, `affs_bread()`, `affs_mark_sb_dirty()`, checksum helpers, `memweight()`, bitmap locks, and block validity geometry.

## Integration points
Used by inode creation, file block allocation/truncation, link-block allocation, object deletion, statfs, mount, unmount, and read/write remount transitions.

## Risks
Bitmap checksum deltas are easy to get wrong after bit changes. Preallocation is per-inode state and must be released on close/writeback/evict/truncate. `affs_free_block()` checks `block > partition_size`, while valid block helpers use `< partition_size`; boundary tests are important. Writable mounts are downgraded to read-only when bitmap validity or checksums fail.

## Test/build signals
Runtime signals include correct `statfs` free counts, no double-free warnings during create/truncate/unlink cycles, read-only fallback on invalid bitmaps, and persistent allocation bitmap checksums after sync/remount.
