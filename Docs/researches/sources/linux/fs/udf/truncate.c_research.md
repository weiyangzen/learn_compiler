# Research: sources/linux/fs/udf/truncate.c

## Purpose
`truncate.c` trims UDF allocation descriptors and frees blocks when file extents shrink, preallocation is discarded, or the last extent must match `i_size`.

## Important APIs/Data Structures
- `extent_trunc()` rewrites a single extent to a new length and frees blocks beyond the new logical end.
- `udf_truncate_tail_extent()` shortens the last extent to `inode->i_size`.
- `udf_discard_prealloc()` removes a trailing not-recorded-but-allocated preallocation extent.
- `udf_truncate_extents()` truncates all extents after EOF, including indirect allocation extension descriptors.
- `extent_position`, `kernel_lb_addr`, extent type bits, `i_lenExtents`, and `i_lenAlloc` are central state.

## Control Flow
Tail truncation walks allocation extents with `udf_next_aext()` until cumulative extent length crosses `i_size`, rewinds to the current descriptor, calls `extent_trunc()`, and verifies that no later extents remain.

Preallocation discard walks to the final extent, remembers the previous descriptor position, deletes the final preallocation descriptor when its type is not-recorded-allocated, frees its blocks, and reduces `i_lenExtents`.

Full extent truncation maps the block containing EOF with `inode_bmap()`, trims that extent to the byte offset within it, computes the remaining allocation-descriptor length, then iterates and deletes/frees all following descriptors. It handles `EXT_NEXT_EXTENT_ALLOCDESCS` by following indirect descriptor blocks and freeing fully discarded indirect blocks.

## Dependencies
This file depends on inode extent iteration and mutation helpers declared in `udfdecl.h`, block freeing from UDF allocation code, tag updates from `misc.c`, and private inode/superblock state.

## Integration Points
UDF setattr/write failure paths call these helpers when file size changes or preallocation must be dropped. `namei.c` uses `udf_truncate_tail_extent()` after writing external symlink data. Inode writeback relies on updated `i_lenAlloc` and `i_lenExtents`.

## Risks
Extent type handling controls whether blocks are freed, retained, or converted to not-allocated descriptors; errors can leak or double-free blocks. Indirect allocation descriptor truncation must update `allocExtDesc.lengthAllocDescs` and descriptor tags consistently. Inline AD-in-ICB inodes are intentionally excluded. Truncation assumes callers use it only for shrinking, not extension.

## Test/Build Signals
Good tests include shrinking files with short and long allocation descriptors, files ending in partial extents, preallocated tails, indirect allocation descriptors, and zero-length truncation. Runtime warnings report too-long extents after EOF and unexpected extra extents. Build coverage requires UDF extent helper APIs and buffer-head metadata dirty tracking.

