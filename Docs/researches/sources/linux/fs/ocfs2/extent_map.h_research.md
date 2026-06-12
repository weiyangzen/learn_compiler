# Research: sources/linux/fs/ocfs2/extent_map.h

## Purpose

`extent_map.h` declares OCFS2's in-memory extent cache structures and block/cluster mapping APIs. It is the shared contract for callers that need logical-to-physical mapping, fiemap output, sparse seek support, xattr extent lookup, and virtual block reads.

## Important APIs/Data Structures

- `struct ocfs2_extent_map_item` stores logical cluster start, physical cluster start, cluster count, extent flags, and list linkage.
- `struct ocfs2_extent_map` stores a list and item count. `OCFS2_MAX_EXTENT_MAP_ITEMS` limits the cache to three entries.
- Public APIs include `ocfs2_extent_map_init`, `ocfs2_extent_map_trunc`, `ocfs2_extent_map_insert_rec`, `ocfs2_get_clusters`, `ocfs2_extent_map_get_blocks`, `ocfs2_fiemap`, `ocfs2_overwrite_io`, `ocfs2_seek_data_hole_offset`, `ocfs2_xattr_get_clusters`, `ocfs2_read_virt_blocks`, and `ocfs2_figure_hole_clusters`.
- `ocfs2_read_virt_block` is a one-block inline wrapper around `ocfs2_read_virt_blocks`.

## Control Flow

There is minimal control flow in this header. The inline `ocfs2_read_virt_block` validates that the caller supplied a non-null buffer-head pointer, then delegates to the multi-block read helper with one block and no read flags.

## Dependencies

The header requires declarations for kernel `inode`, `file`, `buffer_head`, `fiemap_extent_info`, and OCFS2 extent-list structures from surrounding includes. It intentionally exposes only the small cache layout and function prototypes.

## Integration Points

The cache structures are embedded in OCFS2 inode state. File I/O, fiemap, sparse seek, xattr, inode refresh, truncate, and reflink paths use these APIs to map or invalidate extents.

## Risks

The cache size is part of the implementation contract; increasing it would require smarter lookup/merge behavior in `extent_map.c`. Callers must understand that `p_cluster == 0` represents a hole for normal file mappings. The inline wrapper prints and returns `-EINVAL` for a null `bh`, so misuse is caught but not silently ignored.

## Test/Build Signals

Compilation of all mapping consumers validates declarations. Runtime signals include correct logical-to-physical block reads, safe behavior with sparse files, correct xattr extent lookup, and absence of stale mappings after allocation changes.
