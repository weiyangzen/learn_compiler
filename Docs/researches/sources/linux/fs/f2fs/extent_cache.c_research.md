# Research: sources/linux/fs/f2fs/extent_cache.c

## Purpose
`extent_cache.c` implements F2FS per-inode extent caches. It maintains read extents for logical-to-physical block lookups and block-age extents for hot/warm/cold data classification. The file owns extent tree lifecycle, lookup, insertion, merging, invalidation, shrinking, zombie-tree cleanup, and slab-cache setup.

## Important APIs/Data Structures
- `enum extent_type`: distinguishes read extents (`EX_READ`) from block-age extents (`EX_BLOCK_AGE`).
- `struct extent_info`: stores file offset and length plus either physical block information for read extents or age/last-allocation counters for age extents.
- `struct extent_node`: rb-tree node and global-list entry holding one extent and a backpointer to its tree.
- `struct extent_tree`: per-inode, per-type cache containing an rb-tree, cached last-hit node, largest read extent, lock, inode number, type, and node count.
- `struct extent_tree_info`: per-superblock cache state with a radix tree of extent trees, a global extent-node LRU list, a zombie-tree list, locks, and aggregate counters.
- Public read-cache functions include `f2fs_lookup_read_extent_cache()`, `f2fs_lookup_read_extent_cache_block()`, `f2fs_update_read_extent_cache()`, `f2fs_update_read_extent_cache_range()`, and `f2fs_shrink_read_extent_tree()`.
- Public age-cache functions include `f2fs_lookup_age_extent_cache()`, `f2fs_update_age_extent_cache()`, `f2fs_update_age_extent_cache_range()`, and `f2fs_shrink_age_extent_tree()`.
- Lifecycle functions include `sanity_check_extent_cache()`, `f2fs_init_read_extent_tree()`, `f2fs_init_age_extent_tree()`, `f2fs_init_extent_tree()`, `f2fs_destroy_extent_node()`, `f2fs_drop_extent_tree()`, `f2fs_destroy_extent_tree()`, `f2fs_init_extent_cache_info()`, `f2fs_create_extent_cache()`, and `f2fs_destroy_extent_cache()`.

## Control Flow
Initialization starts at superblock setup with `f2fs_init_extent_cache_info()`, which initializes both cache-type roots and block-age tuning values. Global slab caches are created by `f2fs_create_extent_cache()`. Per-inode trees are allocated by `__grab_extent_tree()` and stored in `F2FS_I(inode)->extent_tree[type]`. Read extent trees can be seeded from the raw inode's largest extent by `f2fs_init_read_extent_tree()`, while age extent trees are created by `f2fs_init_age_extent_tree()` or `f2fs_init_extent_tree()`.

Lookup uses `__lookup_extent_tree()`. For read extents it first checks the cached largest extent. It then searches the cached node and rb-tree with `__lookup_extent_node()`. A hit copies `extent_info` to the caller, updates hit statistics, moves the node to the tail of the global extent list, and refreshes `cached_en`. Device-aliasing inodes use the stored largest extent but bypass ordinary rb-tree lookup.

Updates flow through `__update_extent_cache()` or range wrappers into `__update_extent_tree_range()`. The updater locks the tree, drops overlapping largest-read-extent state, finds the first overlapping node and neighbor insertion points, invalidates or splits all overlapping existing extents, then inserts or merges the new extent if appropriate. Read extents merge only when file offsets and physical blocks are contiguous, with compression length constraints. Age extents merge when adjacent ranges have similar age and last-block counters. Small fragmented read updates can set `FI_NO_EXTENT` and destroy cached nodes.

Block-age updates call `__get_new_block_age()`, which derives age from `allocated_data_blocks`, prior age-cache entries, and the configured weight. Invalid partial-last-block and bad block-address cases are skipped.

Shrinking uses `__shrink_extent_tree()`. It first tries to reclaim zombie trees, freeing their nodes and removing empty trees from the radix tree. It then reclaims LRU extent nodes from the global extent list using trylocks to avoid blocking on busy trees. Destroy paths either move still-linked inode trees with nodes to the zombie list or synchronously free nodes, remove radix entries, and free the tree.

## Dependencies
- Linux radix tree, rb-tree cached root, list, mutex, spinlock, rwlock, atomics, and slab APIs.
- F2FS inode flags and mount options including read extent cache, age extent cache, compressed file state, readonly feature state, device aliasing, cold-file classification, and `FI_NO_EXTENT`.
- F2FS block-address validation, inode raw extent storage, checkpoint error state, dirty inode marking, tracepoints, and statistic counters.
- Compression-specific logic affects mergeability and supports compressed read extent insertion when compression is enabled.

## Integration Points
- `data.c` uses read extent lookup in read paths, write preparation, block mapping, direct I/O mapping, and bmap/fiemap-style flows.
- Node and data-block update paths call `f2fs_update_read_extent_cache()` and `f2fs_update_age_extent_cache()` when dnode block addresses change.
- Debug statistics read total tree, zombie tree, node counts, and hit counters from this subsystem.
- Shrinker code calls the shrink functions to reclaim read or age extent memory under pressure.
- Inode lifecycle code initializes, drops, or destroys extent trees during inode load, truncation/invalidation, and eviction.

## Risks
- Extent update is mutation-heavy: overlapping ranges can split nodes into left and right fragments, merge with neighbors, or delete nodes. Incorrect insertion-point invalidation can corrupt the rb-tree.
- The largest read extent is duplicated in inode-visible state and must be invalidated or written back carefully; stale largest extents can map reads to wrong blocks.
- Cache eligibility is subtle. Compressed writable files, cold files, device aliases, readonly images, recovered files before shrinker registration, and `FI_NO_EXTENT` all alter behavior.
- Shrinking relies on lock ordering across the global tree mutex, per-tree lock, and global extent-list spinlock. Trylock refresh behavior must avoid freeing nodes that another path is using.
- Age calculations depend on a monotonic-ish allocated-block counter and overflow handling; bad weighting or invalid update points can misclassify data temperature.
- Device-alias sanity checks must reject aliases to meta devices, zoned devices, or inconsistent device ranges.

## Test/Build Signals
- Build coverage should include compression enabled and disabled, plus mount options for read extent cache and age extent cache.
- Runtime tests should cover extent lookup hits via largest, cached node, and rb-tree paths; misses; contiguous merge; overlapping invalidation; left/right splits; and `FI_NO_EXTENT` fallback.
- Data-path tests should verify correct reads after overwrite, truncate, direct I/O allocation, compressed cluster mapping, and block relocation.
- Memory-pressure tests should exercise both zombie-tree reclamation and LRU node shrinking.
- Debugfs status should show plausible extent tree, zombie tree, node, and hit-ratio counters while workloads run.
- Corruption tests should cover invalid raw inode extents and device-alias extent mismatches.
