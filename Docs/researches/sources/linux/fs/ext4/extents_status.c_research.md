# Research: sources/linux/fs/ext4/extents_status.c

## Purpose

`extents_status.c` implements ext4's per-inode in-memory extent status tree and the bigalloc pending reservation tree. The extent status tree caches logical ranges as written, unwritten, delayed, or holes so block mapping, FIEMAP, SEEK_DATA/SEEK_HOLE, writeback, and bigalloc accounting can avoid repeatedly scanning page cache or the on-disk extent tree.

The file also registers and implements a shrinker that reclaims discretionary cached entries under memory pressure. Delayed extents are marked as must-keep because correctness for delayed allocation, FIEMAP, seek behavior, and bigalloc accounting depends on them.

## Important APIs and Data Structures

- `ext4_es_cachep`: slab cache for `struct extent_status` objects.
- `ext4_pending_cachep`: slab cache for `struct pending_reservation` objects.
- `struct extent_status`: red-black tree node containing logical start, logical length, physical block plus encoded status bits.
- `struct ext4_es_tree`: per-inode RB root and `cache_es` pointer for the most recently used extent.
- `struct pending_reservation`: RB node keyed by logical cluster for bigalloc reservation state.
- Public extent status APIs include `ext4_init_es()`, `ext4_exit_es()`, `ext4_es_init_tree()`, `ext4_es_insert_extent()`, `ext4_es_cache_extent()`, `ext4_es_remove_extent()`, `ext4_es_find_extent_range()`, `ext4_es_lookup_extent()`, `ext4_es_scan_range()`, `ext4_es_scan_clu()`, and `ext4_clear_inode_es()`.
- Shrinker APIs are `ext4_es_register_shrinker()`, `ext4_es_unregister_shrinker()`, and `ext4_seq_es_shrinker_info_show()`.
- Pending reservation APIs are `ext4_init_pending()`, `ext4_exit_pending()`, `ext4_init_pending_tree()`, `ext4_remove_pending()`, `ext4_is_pending()`, and `ext4_es_insert_delayed_extent()`.

## Control Flow

Initialization creates slab caches through `ext4_init_es()` and `ext4_init_pending()`. Per-inode trees are initialized with `ext4_es_init_tree()` and `ext4_init_pending_tree()`. Per-superblock shrinker state is initialized in `ext4_es_register_shrinker()`, including counters, inode list state, and `shrinker_alloc()`.

Lookup is handled by `ext4_es_lookup_extent()`. It first checks the per-tree `cache_es` pointer under `i_es_lock`, then searches the RB tree. On hit it copies the cached range to the caller, marks the in-tree entry referenced, optionally returns the next logical extent start and ES sequence number, and increments hit counters. On miss it increments miss counters.

Range discovery uses `__es_find_extent_range()`, wrapped by `ext4_es_find_extent_range()`. It finds the first extent in or after a logical range that satisfies a caller-provided predicate. `ext4_es_scan_range()` and `ext4_es_scan_clu()` reduce that to boolean tests over a block range or cluster.

Insertion for persistent mapping updates uses `ext4_es_insert_extent()`. It rejects delayed status through this path, removes overlapping ES entries, inserts the new written/unwritten/hole entry, merges adjacent compatible entries, revises bigalloc pending reservations when necessary, increments `i_es_seq`, and releases delayed allocation reservations after the tree update. It retries with nofail preallocations if atomic allocation under the write lock fails.

Caching on-disk information uses `ext4_es_cache_extent()`. This function only inserts if the range has no conflicting ES information or if removed overlaps match the requested status. It warns on conflicts except for the allowed case where an on-disk hole overlaps a delayed extent.

Delayed allocation insertion uses `ext4_es_insert_delayed_extent()`. It removes overlaps, inserts a delayed extent with sentinel physical block storage, and adds pending cluster reservations for allocated edge clusters in bigalloc filesystems. Delayed extents are must-keep and are not counted as shrinkable entries.

Removal uses `ext4_es_remove_extent()`, which wraps `__es_remove_extent()`. The internal routine trims, splits, or deletes overlapping ES entries, counts delayed reservations released by the removed range, updates pending reservations for bigalloc, invalidates `cache_es`, and returns reservation counts so the caller can release delayed allocation space.

Shrinking uses `ext4_es_scan()` and `__es_shrink()`. The shrinker walks the superblock inode list, tries to take each inode's `i_es_lock`, skips precached inodes on the first pass, and calls `es_reclaim_extents()`. Reclamation clears referenced bits on first pass and frees non-must-keep entries on subsequent eligible scans.

Clearing uses `ext4_clear_inode_es()`. It removes only discretionary entries and leaves must-keep delayed extents intact, then clears the `EXT4_STATE_EXT_PRECACHED` inode state.

Pending reservation maintenance uses `__insert_pending()`, `__remove_pending()`, `__get_pending()`, and `__revise_pending()`. `__revise_pending()` decides whether edge clusters should gain or lose pending reservations after delayed blocks become written or unwritten extents.

## Dependencies

The file depends on RB tree operations, slab caches, percpu counters, shrinkers, spinlocks, read/write locks, list operations, proc/seq reporting, ext4 inode/superblock structures, tracepoints, and KUnit static stubs.

Key ext4 dependencies include:

- `EXT4_I(inode)->i_es_lock`, `i_es_tree`, `i_pending_tree`, `i_es_seq`, `i_es_list`, `i_es_all_nr`, `i_es_shk_nr`, and `i_es_shrink_lblk`.
- `EXT4_SB(sb)->s_es_stats`, `s_es_list`, `s_es_lock`, `s_es_nr_inode`, `s_cluster_ratio`, and `s_cluster_bits`.
- Bigalloc conversion macros such as `EXT4_B2C`, `EXT4_C2B`, `EXT4_LBLK_CMASK`, `EXT4_LBLK_CFILL`, and `EXT4_LBLK_COFF`.
- Delayed allocation reservation helpers `ext4_da_update_reserve_space()` and `ext4_da_release_space()`.
- Optional aggressive consistency checks that include `ext4_extents.h` and compare ES insertions against `ext4_find_extent()` or `ext4_ind_map_blocks()`.

## Integration Points

- `extents.c` caches discovered written/unwritten/hole extents through `ext4_es_cache_extent()` and updates real mapping changes through `ext4_es_insert_extent()` or `ext4_es_remove_extent()`.
- Delayed allocation code inserts delayed ranges through `ext4_es_insert_delayed_extent()` and uses scan/lookup helpers to distinguish delayed blocks from holes.
- FIEMAP and seek-style operations use lookup and range scans to report delayed extents and holes without scanning page cache.
- Bigalloc block freeing and allocation paths query `ext4_is_pending()` or remove pending reservations to keep reserved cluster accounting consistent.
- Memory reclaim integrates through the kernel shrinker API and per-superblock stats, while `/proc` style reporting uses `ext4_seq_es_shrinker_info_show()`.
- Fast-commit replay is special-cased: most public ES operations return immediately while `EXT4_FC_REPLAY` is set, avoiding reliance on transient cache state during replay.

## Risks

- ES consistency is critical because mapping paths trust the ES tree. The large header comment documents required locking and cache update rules; violating them can make ext4 return stale mappings.
- The tree allows on-demand caching, so absence of an ES entry is not the same as a hole. Callers must interpret misses carefully.
- Status bits are packed into the high bits of `es_pblk`; overflow or misuse would corrupt physical block values or status decoding. The shrinker registration has `BUILD_BUG_ON(ES_SHIFT < 48)` to protect physical block width.
- Merging and removal must preserve logical ordering and physical contiguity. Bugs here can create overlapping ranges or lose delayed reservation accounting.
- Nofail retry loops are necessary because many operations first allocate with `GFP_ATOMIC` while holding `i_es_lock`. Incorrect retry handling could leak preallocations or spin.
- Bigalloc pending reservation accounting is subtle. Edge clusters, delayed extents spanning partial clusters, and written/unwritten sharing can cause quota or reserved-cluster drift if pending reservations are revised incorrectly.
- Shrinker paths intentionally skip must-keep delayed extents. If a delayed extent were misclassified as reclaimable, correctness of delayed allocation and FIEMAP/seek semantics would be affected.
- Aggressive test hooks call into extent or indirect mapping paths and assume appropriate higher-level locks; they are diagnostic, not normal runtime synchronization.

## Test and Build Signals

- `ES_DEBUG__` enables verbose tree printing, while default builds use `no_printk()`.
- `ES_AGGRESSIVE_TEST__` is defined in the header, so aggressive insert consistency checks are compiled for this source as written.
- Runtime tracepoints include ES lookup, insert, cache, remove, find-range, shrink count/scan, and delayed insertion events.
- Shrinker statistics report total objects, reclaimable objects, cache hits/misses, inode list size, average scan time, average shrunk objects, and max scan time.
- KUnit exports in `extents.c` expose several ES functions for ext4 tests, so changes here can be validated through those test entry points when `CONFIG_EXT4_KUNIT_TESTS` is enabled.
- Functional signals include correct behavior for delayed allocation writeback, FIEMAP delayed/hole reporting, SEEK_DATA/SEEK_HOLE, bigalloc reservation counts, cache clearing through `EXT4_IOC_CLEAR_ES_CACHE`, and memory-pressure reclaim.
