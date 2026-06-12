# Research: sources/linux/fs/ocfs2/extent_map.c

## Purpose

`extent_map.c` implements OCFS2 block and cluster mapping helpers. It maintains a deliberately small in-memory extent cache per inode, performs uncached extent tree lookups when needed, translates logical clusters/blocks to physical storage, and supports fiemap, SEEK_DATA/SEEK_HOLE, overwrite detection, xattr extent lookups, and virtual block reads.

## Important APIs/Data Structures

- `struct ocfs2_extent_map` and `struct ocfs2_extent_map_item` form a three-entry LRU-style extent cache stored in `ocfs2_inode_info`.
- `ocfs2_extent_map_init`, `ocfs2_extent_map_trunc`, and `ocfs2_extent_map_insert_rec` manage cached extent records.
- `ocfs2_get_clusters` maps a logical cluster to a physical cluster and returns hole lengths and extent flags.
- `ocfs2_extent_map_get_blocks` maps logical block numbers for buffer-head readers.
- `ocfs2_fiemap`, `ocfs2_overwrite_io`, `ocfs2_seek_data_hole_offset`, `ocfs2_xattr_get_clusters`, and `ocfs2_read_virt_blocks` are public consumers of extent tree mapping.

## Control Flow

Lookup first tries `ocfs2_extent_map_lookup` under `ip_lock`. A cache hit computes physical cluster and remaining length directly. On a miss, `ocfs2_get_clusters` reads the dinode, calls `ocfs2_get_clusters_nocache`, converts the returned extent record to caller-relative offsets, and inserts non-hole records into the cache.

The uncached path walks either the dinode extent list or a leaf extent block found by `ocfs2_find_leaf`. It validates extent-list depth and record counts, searches for a record containing the requested cluster, computes hole size with `ocfs2_figure_hole_clusters`, and optionally determines whether the extent is the last logical mapping.

Fiemap takes a metadata lock and `ip_alloc_sem`, handles inline data and fast symlinks separately, then emits extents from repeated uncached lookups. SEEK_DATA/SEEK_HOLE similarly locks, walks extents and holes, treats unwritten extents as holes, and updates the requested offset. Virtual block reads repeatedly map ranges, reject holes, and call `ocfs2_read_blocks`.

## Dependencies

This file depends on OCFS2 allocation tree helpers, inode block I/O, DLM inode locking, superblock cluster/block conversion helpers, symlink detection, address-space helpers, and Linux fiemap APIs. Correctness relies on callers holding `ip_alloc_sem` where noted so allocation trees do not change mid-lookup.

## Integration Points

- `file.c` uses `ocfs2_get_clusters`, `ocfs2_overwrite_io`, `ocfs2_seek_data_hole_offset`, and fiemap hooks.
- `dlmglue.c` invalidates the map during inode metadata refresh.
- Reflink/remap paths truncate extent maps after shared-block changes.
- Xattr code can use `ocfs2_xattr_get_clusters` for xattr extent lists.
- Buffer-head readers use `ocfs2_read_virt_block(s)` to read logical metadata/data blocks through physical mappings.

## Risks

The cache is intentionally tiny and liberal about inserts; callers must call `ocfs2_extent_map_trunc` when records are deleted or remapped, or stale physical mappings may be used. Hole size calculations cross leaf boundaries and can return very large ranges, so overflow and boundary handling matter. Inline-data files return `-ERANGE` from cluster mapping and must be handled by callers. `ocfs2_read_virt_blocks` treats holes as `-EIO`, which is correct for metadata-style reads but risky if used for sparse user data without checks.

## Test/Build Signals

Build signals include successful compilation of fiemap, xattr, and buffer-head read paths. Runtime signals include correct `filefrag`/fiemap output, correct `lseek(SEEK_DATA/SEEK_HOLE)` behavior for holes and unwritten extents, no stale reads after truncate/reflink/remap, correct direct and buffered I/O mapping, and error detection for corrupt extent lists or bad zero block records.
