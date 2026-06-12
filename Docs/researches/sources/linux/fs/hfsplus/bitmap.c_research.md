# Research: sources/linux/fs/hfsplus/bitmap.c

## Purpose
Manages allocation and freeing of HFS+ allocation blocks in the allocation file bitmap.

## Important APIs/Data Structures
`hfsplus_block_allocate()` scans and sets clear bits, returning a start block and updating requested length. `hfsplus_block_free()` clears a range of bits. Uses `struct hfsplus_sb_info::alloc_file`, `alloc_mutex`, `free_blocks`, `total_blocks`, and page-cache pages containing big-endian bitmap words.

## Control Flow
Allocation locks the allocation mutex, reads the page containing the requested offset, scans partial and full 32-bit words for the first zero bit, marks a contiguous run up to `*max` or the next allocated bit, dirties touched pages, decrements `free_blocks`, and marks the MDB dirty. Freeing validates range, clears partial/full/final words across pages, increments `free_blocks`, and marks dirty.

## Dependencies
Uses page-cache reads, local page mapping, endian helpers, HFS+ MDB dirty marking, and allocation geometry from the superblock.

## Integration Points
Called by `hfsplus_file_extend()` and `hfsplus_free_extents()` in `extents.c`. The allocation file itself is an HFS+ metadata inode initialized elsewhere.

## Risks
Bitmap allocation returns `size` as sentinel failure, so callers must compare against limits. I/O errors while crossing pages abort allocation/free and can leave partial updates only if they happened before the failing read. Freeing does not verify bits were previously allocated.

## Test/Build Signals
Signals include file growth, truncation, deletion, free-space accounting from statfs, and fsck-clean allocation bitmap after stress allocation.
