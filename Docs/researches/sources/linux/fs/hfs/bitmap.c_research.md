# Research: sources/linux/fs/hfs/bitmap.c

## Purpose
`bitmap.c` manages the HFS volume bitmap: finding free allocation blocks, marking them allocated, clearing them on free, updating free block counts, and dirtying bitmap metadata.

## Important APIs/data structures
The core helper is `hfs_find_set_zero_bits`, which scans a big-endian 32-bit bitmap for zero bits and sets up to the requested maximum contiguous run. Public functions are `hfs_vbm_search_free` and `hfs_clear_vbm_bits`. The functions use `HFS_SB(sb)->bitmap`, `fs_ablocks`, `free_ablocks`, and `bitmap_lock`.

## Control flow
Allocation search validates a nonzero request, locks the bitmap, scans from the requested goal to the end, wraps to zero if needed, returns zero length when full, decrements `free_ablocks` by the actual allocated run, marks the bitmap dirty, and unlocks. Clearing validates range, locks the bitmap, masks partial leading/trailing words and zeroes full words, increments `free_ablocks`, unlocks, and marks the bitmap dirty.

## Dependencies
The file depends on `hfs_fs.h` for superblock accessors, bitmap dirtying, debug logging, endian types, and mutex state. It assumes the bitmap is 32-bit aligned and stored in big-endian bit order.

## Integration points
HFS block allocation and free code call these helpers when assigning or releasing allocation blocks. Dirtying the bitmap integrates with MDB/superblock writeback so allocation state reaches disk.

## Risks
The helper intentionally may read past the logical bit count within the final 32-bit word, so the in-memory bitmap must be padded and valid. `hfs_clear_vbm_bits` does not verify bits were previously set despite comments mentioning that error; double-free may inflate `free_ablocks`. `start + count` uses small input types but still should be treated carefully near limits.

## Test/build signals
Runtime tests should allocate from a goal, wrap allocation, handle full bitmap, allocate partial extents when fragmented, clear leading/middle/trailing ranges, and verify `free_ablocks` and dirty flags. Build signals are symbol linkage from HFS allocator code to these functions.
