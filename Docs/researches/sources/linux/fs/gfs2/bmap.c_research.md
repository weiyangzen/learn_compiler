# Research: sources/linux/fs/gfs2/bmap.c

## Purpose
Implements GFS2 block mapping and allocation: stuffed-inode unstuffing, metadata tree traversal, iomap begin/end operations, block allocation, truncate and hole punching, journal extent mapping, allocation-needed checks, and writeback mapping.

## Important APIs and Data Structures
- `struct metapath` stores buffer heads and pointer indexes along a GFS2 metadata tree.
- `gfs2_iomap_ops`, `gfs2_iomap_write_ops`, and `gfs2_writeback_ops` are exported operation tables for iomap read/write/writeback.
- `gfs2_block_map()`, `gfs2_iomap_get()`, `gfs2_iomap_alloc()`, `gfs2_get_extent()`, and `gfs2_alloc_extent()` expose block lookup/allocation.
- `gfs2_unstuff_dinode()` converts inline stuffed data to block-backed form.
- `gfs2_setattr_size()`, `gfs2_truncatei_resume()`, `gfs2_file_dealloc()`, and `__gfs2_punch_hole()` handle size changes and deallocation.
- `gfs2_map_journal_extents()` and `gfs2_free_journal_extents()` cache physical journal layout.

## Control Flow
Lookup begins by deriving a metapath for a logical block, reading the dinode, handling stuffed data as inline iomap, then walking indirect blocks to find mapped extents or holes. `gfs2_extent_length()` coalesces contiguous disk blocks, while hole walking computes hole sizes through metadata traversal. Write allocation may first unstuff inline data, reserve space, grow tree height/depth, allocate indirect and data blocks, update metadata pointers, and return a mapped iomap marked new/merged.

The iomap write begin path coordinates glock state, quota/resource reservations, unstuffing, allocation checks, and optional buffered write folio handling. The end path updates inode size and timestamps and releases reservations. `gfs2_block_map()` adapts the same mapping machinery to buffer-head callers.

Truncation and hole punching split into start, deallocation, and end phases. `punch_hole()` walks metadata bottom-up and right-to-left, frees data/indirect blocks through resource groups, updates quota/statfs and dinode state in transactions, and preserves crash consistency with `GFS2_DIF_TRUNC_IN_PROG`. Partial-block holes are zeroed before full-block deallocation.

## Dependencies
Depends on buffer-head metadata I/O, iomap, GFS2 glocks, resource groups, quota, transactions, log/revoke handling, directory helpers for unstuffing directories, address-space helpers, and GFS2 tracepoints.

## Integration Points
`aops.c` uses `gfs2_iomap_ops` and `gfs2_writeback_ops` for reads and writeback. Directory code calls allocation helpers when writing directory blocks. File and inode operations use size and hole-punch functions for truncate/fallocate behavior. Journal setup uses the journal extent cache to accelerate log I/O.

## Risks
Metadata-tree growth and shrink paths are complex and crash-sensitive. Reservation sizing must account for data, indirect, statfs, quota, and revoke blocks. Stuffed-to-unstuffed conversion must preserve inline data and directory metadata. Hole punching deliberately works bottom-up to avoid freeing parent metadata too early; interruption handling depends on truncate-in-progress state. Incorrect extent coalescing or boundary flags can corrupt writeback or read-ahead behavior.

## Test and Build Signals
Runtime signals include successful buffered and direct writes across stuffed size boundaries, sparse file reads, truncate resume after interrupted shrink, hole punching with partial block zeroing, journal extent mapping logs, and no GFS2 consistency withdrawals. Build signals include iomap API compatibility and all prototypes in `bmap.h` matching this file.
