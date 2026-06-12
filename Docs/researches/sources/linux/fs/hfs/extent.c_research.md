# Research: sources/linux/fs/hfs/extent.c

## Purpose
Manages HFS file fork extent mapping, overflow extent records, block allocation, fork freeing, and truncation.

## Important APIs/Data Structures
`hfs_ext_keycmp()` compares extents-tree keys. `hfs_ext_find_block()` maps a logical allocation-block offset within a three-entry `hfs_extent_rec`. `hfs_ext_write_extent()`, `hfs_free_fork()`, `hfs_get_block()`, `hfs_extend_file()`, and `hfs_file_truncate()` implement the exported fork management API. Per-inode state uses `first_extents`, `cached_extents`, `cached_start`, `cached_blocks`, `alloc_blocks`, `phys_size`, and flags `HFS_FLG_EXT_DIRTY`/`HFS_FLG_EXT_NEW`.

## Control Flow
Block mapping converts filesystem blocks to allocation blocks, uses inline extents first, then reads the overflow tree into the cached extent record. Extension chooses a goal from the last inline/cached extent, allocates bitmap space, appends to existing extents if contiguous/room exists, or writes the old cached extent and starts a new overflow record. Truncation frees extents from the end, removes overflow records no longer needed, and updates physical size and inode byte counts.

## Dependencies
Uses HFS B-tree helpers, allocation bitmap helpers `hfs_vbm_search_free()` and `hfs_clear_vbm_bits()`, inode dirtying, and superblock allocation geometry from `hfs_sb_info`.

## Integration Points
Used by generic block I/O from `inode.c`, B-tree file growth from `btree.c`, catalog delete resource-fork cleanup, and inode writeback.

## Risks
HFS uses 16-bit allocation-block indexes in extents, making overflow and bounds handling important. Truncate notes missing error handling. Freeing partial extents must keep bitmap, inline extents, overflow tree, and inode counters synchronized.

## Test/Build Signals
Signals include buffered/direct I/O, sparse-ish extending writes rejected correctly, truncation, large files requiring overflow extents, and fsck-clean bitmap/extents after deletion.
