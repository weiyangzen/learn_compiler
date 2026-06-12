# Research: sources/linux/fs/btrfs/extent_map.h

## Purpose

`extent_map.h` defines the in-memory representation and API for Btrfs file extent mappings. These mappings cache how logical file ranges correspond to disk extents, holes, inline data, preallocation, compression, and fsync/logging state. The header is the contract between extent-map implementation, file extent lookup, read/writeback, ordered extent completion, fsync, and memory reclaim.

## Important APIs and Data Structures

- Sentinel physical addresses: `EXTENT_MAP_LAST_BYTE`, `EXTENT_MAP_HOLE`, and `EXTENT_MAP_INLINE`.
- Extent-map flags: `EXTENT_FLAG_PINNED`, compression flags for zlib/lzo/zstd, `EXTENT_FLAG_PREALLOC`, `EXTENT_FLAG_LOGGING`, and `EXTENT_FLAG_MERGED`.
- `struct extent_map` stores rb-tree linkage, logical `start` and `len`, disk bytenr and disk length, file extent offset, decompressed `ram_bytes`, generation, flags, refcount, and modified/logging list linkage.
- `struct extent_map_tree` stores the rb-tree root, `modified_extents` list used by fast fsync, and an rwlock.
- Inline helpers set/query compression, test whether a map is in the rb-tree, compute the effective block start, and compute the exclusive logical end with wrap protection.
- Declared APIs cover tree initialization, lookup/search, add/remove/drop/replace/split operations, allocation/freeing, unpinning, logging cleanup, and shrinker work setup.

## Control Flow

Callers initialize each inode's `extent_map_tree`, allocate a map, populate fields from a file extent item or generated hole/prealloc state, and add it with `btrfs_add_extent_mapping()`. Reads and writes query the tree with strict lookup or nearby search. Ordered extent completion clears pinned state with `btrfs_unpin_extent_cache()`; fsync/logging code uses `modified_extents` and clears logging with `btrfs_clear_em_logging()`. Truncation, invalidation, COW, and extent replacement call range drop/replace/split helpers. Memory pressure schedules `btrfs_free_extent_maps()`.

The inline block-start helper is central: compressed extents use `disk_bytenr` directly, uncompressed regular extents add `offset`, and hole/inline sentinels are returned unchanged. This gives read/writeback code one API for converting map state into a bio target while preserving compressed extent semantics.

## Dependencies

The header depends on Linux compiler annotations, spinlock types, rbtrees, lists, refcounts, and Btrfs filesystem/compression definitions from `fs.h`. It forward-declares `btrfs_inode` and `btrfs_fs_info` for API signatures.

## Integration Points

- Data I/O uses extent maps to turn file offsets into disk bytenrs or to detect holes/inline data.
- Fsync and logging use `modified_extents`, generations, and logging flags to determine whether fast logging is safe.
- Ordered extent and delalloc paths pin, split, replace, and unpin extent maps during writeback completion.
- Release-folio and filesystem shrinker paths reclaim unpinned maps through the public removal/drop/shrinker APIs.
- Compression code relies on compression flags and compressed block-start behavior.

## Risks

- The structure is intentionally compact; adding fields increases memory pressure because many maps can exist per filesystem.
- Sentinel values are near `U64_MAX`; arithmetic must not treat them as normal bytenrs.
- `btrfs_extent_map_end()` returns an exclusive end and saturates on wrap. Callers mixing inclusive and exclusive ends can create off-by-one truncation or overlap bugs.
- Compression flags are individual bits; code setting more than one compression bit would make `btrfs_extent_map_compression()` choose the first matching type.
- `EXTENT_FLAG_MERGED` is not on-disk state and should be ignored when comparing persistent extent properties.

## Test and Build Signals

- Header changes should compile with all users of extent-map fields and helpers, especially `extent_map.c`, `extent_io.c`, file extent lookup, ordered extent, and fsync code.
- Tests should cover holes, inline extents, compressed extents, prealloc extents, merged extents, wraparound end handling, and reclaim/drop paths.
- Debug validation in `extent_map.c` is the main build/runtime signal for alignment and field consistency.
