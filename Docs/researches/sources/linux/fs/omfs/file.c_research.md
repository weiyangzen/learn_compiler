# Research: sources/linux/fs/omfs/file.c

## Purpose
This file implements OMFS regular file operations and extent mapping. It initializes extent tables, grows files by allocating clusters, maps logical file blocks to physical blocks, truncates file storage, and connects OMFS mapping logic to generic buffered read/write helpers.

## Important APIs and Data Structures
- Exported operation tables: `omfs_file_operations`, `omfs_file_inops`, and `omfs_aops`.
- Exported helpers: `omfs_make_empty_table()` initializes an empty extent table, and `omfs_shrink_inode()` frees file extents when truncating to zero.
- `struct omfs_extent` contains `e_next`, `e_extent_count`, and a flexible array of `struct omfs_extent_entry`.
- `struct omfs_extent_entry` maps a starting cluster and block count.
- `omfs_get_block()` is the central block mapper used by read, write, readahead, writepages, and bmap.

## Control Flow
- New regular files receive an empty extent table through `omfs_make_empty_table()`.
- Reads call `omfs_read_folio()` or `omfs_readahead()`, which use generic block helpers with `omfs_get_block()`.
- Writes call `omfs_write_begin()`, which uses `block_write_begin()` and `omfs_get_block()` with create enabled. If block allocation fails after size growth, `omfs_write_failed()` rolls back page cache and truncates storage.
- `omfs_get_block()` walks the inode's base extent table and any continuation tables. For each table it validates the owning header, checks extent count bounds, and uses `find_block()` to resolve the logical block. If no mapping exists and creation is requested, it calls `omfs_grow_extent()`.
- `omfs_grow_extent()` first tries to extend the last extent by one adjacent block, then allocates a new cluster/range and inserts a new extent entry before the terminator.
- `omfs_setattr()` handles size changes. It validates the new size, updates `i_size`, calls `omfs_truncate()`, copies attributes, and marks the inode dirty.

## Dependencies
- Generic Linux file, address-space, buffer-head, mpage, and block-mapping helpers.
- OMFS bitmap allocation APIs from `bitmap.c`.
- OMFS inode and validation helpers from `inode.c`/`dir.c`, especially `omfs_bread()` and `omfs_is_bad()`.
- On-disk extent layout constants `OMFS_EXTENT_START` and `OMFS_EXTENT_CONT`.

## Integration Points
- `inode.c` assigns `omfs_file_operations`, `omfs_file_inops`, and `omfs_aops` to regular files.
- Directory creation initializes regular file metadata through `omfs_make_empty()`, which calls `omfs_make_empty_table()`.
- Eviction in `inode.c` calls `omfs_shrink_inode()` for unlinked regular files before freeing inode blocks.
- `bitmap.c` provides allocation and free primitives for extent storage.

## Risks
- `omfs_shrink_inode()` only supports truncate-to-zero; nonzero truncation returns `-EIO` through `omfs_truncate()`, but callers do not surface that error clearly.
- Continuation blocks are parsed on shrink/read, but `omfs_grow_extent()` has a TODO for adding continuation blocks and returns `-EIO` when the first extent table fills.
- Sparse files/holes are not implemented; `omfs_grow_extent()` explicitly has a TODO for holes.
- Extent terminator encoding uses bitwise complement operations, which are easy to misread and should be tested around growth boundaries.
- Bitmap allocation during adjacent growth can leave fragmented extents if adjacent block allocation fails even though larger ranges are available elsewhere.

## Test and Build Signals
- Build validates the address-space operation signatures, especially `write_begin`, `read_folio`, and `mmap_prepare`.
- Runtime tests should cover empty file reads, sequential writes, multi-extent growth, bmap results, write failure cleanup, truncate to zero, attempted truncate to nonzero sizes, and mmap/read/write iteration.
- Images with full extent tables should confirm that missing continuation growth fails predictably rather than corrupting metadata.
