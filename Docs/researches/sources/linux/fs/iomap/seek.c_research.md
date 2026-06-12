# Research: sources/linux/fs/iomap/seek.c

## Purpose
This file implements `SEEK_HOLE` and `SEEK_DATA` support for iomap-based filesystems. It combines filesystem extent maps with page-cache probing for unwritten extents so sparse-file seeking can distinguish real cached data from logical holes.

## Important APIs and Data Structures
The exported APIs are `iomap_seek_hole` and `iomap_seek_data`. Both use `struct iomap_iter` with `IOMAP_REPORT`. Internal helpers `iomap_seek_hole_iter` and `iomap_seek_data_iter` inspect `iter->iomap.type` and call `mapping_seek_hole_data` for `IOMAP_UNWRITTEN` ranges.

## Control Flow
Both entry points reject negative positions and positions at or beyond `i_size` with `-ENXIO`, then iterate from the requested position to EOF. For `SEEK_HOLE`, mapped data advances the iterator, holes stop at the current position, and unwritten ranges ask the page cache whether cached data exists inside the range. For `SEEK_DATA`, holes advance, mapped/inline/delalloc-like non-hole mappings stop at the current position, and unwritten ranges use page-cache probing to find resident data. If no earlier hole is found, `SEEK_HOLE` returns EOF; if no data is found, `SEEK_DATA` returns `-ENXIO`.

## Dependencies
Dependencies are `linux/iomap.h`, `linux/pagemap.h`, filesystem `iomap_ops`, inode size access, and `mapping_seek_hole_data`.

## Integration Points
Filesystems can use these helpers from their `llseek` implementation if they provide report mappings through iomap. The helpers rely on the filesystem mapping layer to classify holes, unwritten extents, and data extents consistently.

## Risks
Unwritten extents are ambiguous: on-disk allocation may read as zeros, but page cache can contain dirty data. Incorrect use of `mapping_seek_hole_data` can make `SEEK_DATA` miss dirty cached bytes or make `SEEK_HOLE` stop too early.

## Test and Build Signals
Sparse-file seek tests should cover holes at EOF, positions beyond EOF, unwritten preallocations with no cache, dirty cached writes into unwritten ranges, and transitions between hole, mapped, and unwritten mappings.
