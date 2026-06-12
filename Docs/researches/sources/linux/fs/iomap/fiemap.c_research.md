# Research: sources/linux/fs/iomap/fiemap.c

## Purpose
This file adapts iomap extent mappings to legacy and modern file extent reporting interfaces. It implements FIEMAP reporting over filesystem-provided iomaps and a legacy `bmap` helper for block-number lookup.

## Important APIs and Data Structures
The public APIs are `iomap_fiemap` and `iomap_bmap`. `iomap_fiemap` drives a `struct iomap_iter` with `IOMAP_REPORT`, translates each non-hole `struct iomap` into `fiemap_fill_next_extent`, and tracks a `prev` iomap so the previous mapping can be emitted once the next mapping boundary is known. `iomap_to_fiemap` converts iomap types and flags to FIEMAP flags such as `FIEMAP_EXTENT_DELALLOC`, `FIEMAP_EXTENT_UNKNOWN`, `FIEMAP_EXTENT_UNWRITTEN`, `FIEMAP_EXTENT_DATA_INLINE`, `FIEMAP_EXTENT_MERGED`, and `FIEMAP_EXTENT_SHARED`.

## Control Flow
`iomap_fiemap` first calls `fiemap_prep` to validate and normalize the requested range. It then loops with `iomap_iter`, invoking `iomap_fiemap_iter` for each mapping. Holes are skipped. For data mappings, the previous mapping is emitted, the current mapping becomes the new previous extent, and the iterator advances fully. After iteration, any remaining previous extent is emitted with `FIEMAP_EXTENT_LAST`. `iomap_bmap` flushes dirty page cache with `filemap_write_and_wait`, requests a single block-sized reported mapping, and returns the mapped sector converted to filesystem block units or zero on error/unmapped data.

## Dependencies
Dependencies are the generic FIEMAP API, `linux/iomap.h`, `linux/pagemap.h`, filesystem `iomap_ops`, and address-space writeback synchronization for `bmap`.

## Integration Points
Filesystems can wire `iomap_fiemap` into inode operations and `iomap_bmap` into address-space operations when their extent layout is available through `iomap_begin`.

## Risks
The `prev`-extent emission pattern means incorrect iterator advancement or stale mappings can drop or duplicate extent records. `iomap_bmap` has a legacy zero-is-error ABI, so callers cannot distinguish holes from errors. Delalloc and inline extent flags must stay aligned with user-visible FIEMAP semantics.

## Test and Build Signals
Useful signals are xfstests FIEMAP coverage over holes, delalloc, unwritten, shared/reflinked, inline, and merged extents. `bmap` should be checked after dirty-cache writeback and for unmapped blocks returning zero.
