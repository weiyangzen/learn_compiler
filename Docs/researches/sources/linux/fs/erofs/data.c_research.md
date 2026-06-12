# Research: sources/linux/fs/erofs/data.c

## Purpose
This file implements metadata buffering, logical-to-physical block mapping, device mapping, iomap integration, read/readahead operations, direct/DAX read paths, fiemap, and regular-file operations for uncompressed EROFS data.

## Important APIs/Data Structures
Important APIs include `erofs_bread`, `erofs_read_metabuf`, `erofs_map_blocks`, `erofs_map_dev`, `erofs_fiemap`, and exported `erofs_aops` and `erofs_file_fops`. Key data structures are `struct erofs_buf`, `struct erofs_map_blocks`, `struct erofs_map_dev`, `struct erofs_iomap_iter_ctx`, and online folio private-state bits.

## Control Flow
Metadata access initializes a buffer against the metabox inode, file-backed mapping, fscache inode, or block-device mapping, then reads the relevant folio and optionally kmap's it. `erofs_map_blocks` maps flat, inline tailpacked, or chunk-based file regions to physical addresses, inline metadata, holes, device ids, and lengths. `erofs_map_dev` resolves device ids against the primary device or extra-device IDR, including flat-device address translation. Iomap begin converts EROFS mappings into `IOMAP_MAPPED`, `IOMAP_INLINE`, or `IOMAP_HOLE`, while read_folio and readahead call iomap. File reads use DAX, direct IO, or buffered reads depending on flags and inode state.

## Dependencies
The file depends on VFS page cache, iomap, DAX, folios, block devices, file-backed and fscache mode helpers, EROFS inode layout fields, tracepoints, and page-cache sharing through `erofs_real_inode`.

## Integration Points
`erofs_get_aops` in `internal.h` selects `erofs_aops` for uncompressed bdev access. Inode setup assigns `erofs_file_fops` to regular files. Compression code uses `z_erofs_iomap_report_ops` for compressed fiemap/seek reporting.

## Risks
Inline data must not cross filesystem blocks; violation is treated as corruption. Device mapping must correctly account for flatdev and multi-device modes. Online folio completion encodes split IO counts, dirty cache flush needs, and errors in `folio->private`, so incorrect balancing can leave folios locked or falsely uptodate.

## Test/Build Signals
Tests should cover flat plain files, inline tailpacked data, chunk-based files, holes, multi-device mappings, file-backed mounts, DAX mmap/read, direct IO alignment reporting, SEEK_DATA/SEEK_HOLE, fiemap, and corrupted inline extents.
