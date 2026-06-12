# Research: sources/linux/fs/btrfs/free-space-tree.c

## Purpose

`free-space-tree.c` implements Btrfs free-space tree support, the on-disk free-space representation that can replace the older v1 cache inode format. It creates, deletes, rebuilds, populates, loads, and mutates free-space tree records for each block group. It supports two storage formats: individual free-space extent items and fixed-size bitmap items, switching between them based on per-block-group thresholds.

## Important APIs/Data Structures

- Root selection: `btrfs_free_space_root()` returns the free-space root for a block group, using a per-global-root offset when extent tree v2 is enabled.
- Threshold setup: `btrfs_set_free_space_tree_thresholds()` computes high/low conversion thresholds from block-group size, sectorsize, bitmap item size, and `BTRFS_FREE_SPACE_BITMAP_BITS`.
- Metadata item lookup: `btrfs_search_free_space_info()` locates the `BTRFS_FREE_SPACE_INFO_KEY` item for a block group.
- Format conversion: `btrfs_convert_free_space_to_bitmaps()` and `btrfs_convert_free_space_to_extents()` rewrite all free-space records in a block group between extent items and bitmap items.
- Mutation APIs: `btrfs_add_to_free_space_tree()`, `btrfs_remove_from_free_space_tree()`, and their test-visible internal variants update free-space items during extent allocation/freeing.
- Tree lifecycle APIs: `btrfs_create_free_space_tree()`, `btrfs_delete_free_space_tree()`, and `btrfs_rebuild_free_space_tree()`.
- Block-group lifecycle APIs: `btrfs_add_block_group_free_space()` and `btrfs_remove_block_group_free_space()`.
- Loading APIs: `btrfs_load_free_space_tree()` fills the in-memory block-group free-space cache from committed free-space tree items.
- Orphan cleanup: `btrfs_delete_orphan_free_space_entries()` removes entries that precede the first block group for non-extent-tree-v2 filesystems.

## Control Flow

Free-space tree creation starts a transaction, marks the tree as being created and untrusted, creates and globally registers the free-space root, walks all block groups in `block_group_cache_tree`, and calls `populate_free_space_tree()` for each. Population inserts a free-space info item, walks extent/metadata items in the relevant extent root, adds gaps as free space, and finally marks `FREE_SPACE_TREE` and `FREE_SPACE_TREE_VALID` compat-ro feature bits before committing.

Mutation begins with `btrfs_add_to_free_space_tree()` or `btrfs_remove_from_free_space_tree()`. Both ignore requests if the feature is disabled, allocate a path, find the containing block group, lock `block_group->free_space_lock`, ensure deferred block-group free-space records are added via `__add_block_group_free_space()`, determine whether the block group currently uses bitmaps, and dispatch to either bitmap modification or extent-item modification.

Extent-item add and remove preserve coalescing invariants. `add_free_space_extent()` searches immediate left and right neighbors, deletes neighbors that exactly touch the new range, inserts one merged extent key, and adjusts extent count. `remove_free_space_extent()` finds the containing extent, deletes it, inserts leftover extents before and/or after the removed range, and adjusts the count.

Bitmap modification finds the bitmap covering the target range, reads the adjacent bits before and after the range, sets or clears bits across all overlapping bitmap items, then computes how the operation changed the number of contiguous free-space extents. `update_free_space_extent_count()` persists that count and triggers conversion to bitmap or extent format when thresholds are crossed.

Format conversion walks backward from the end of the block group. Extent-to-bitmap conversion accumulates extent items into a temporary little-endian bitmap, deletes extent items, marks the info item as using bitmaps, validates the counted extent count, then inserts bitmap items covering the block group. Bitmap-to-extent conversion reads all bitmap items into a temporary bitmap, deletes bitmap items, clears the bitmap flag, scans set-bit runs, and inserts extent items.

Loading uses the committed root. `btrfs_load_free_space_tree()` searches the info item with locking skipped and commit-root search enabled, reads count and flags, then walks following items. `load_free_space_extents()` adds each extent item to the in-memory block-group cache. `load_free_space_bitmaps()` scans bitmap bits into contiguous ranges and adds them to the cache. Both validate the number of free-space extents found against the info item.

Delete and rebuild are transaction-based. Delete clears compat-ro feature bits, deletes all free-space tree items, removes the root item/global root, frees the root node, and commits. Rebuild clears the existing tree, repopulates block groups that were not already added during rebuild-side pending block-group creation, sets feature bits, commits, and clears the untrusted flag.

## Dependencies

This file depends on `free-space-tree.h` for bitmap constants and public prototypes, and on `fs.h` for feature flag macros, mount state flags, block-group cache tree access, and fs-wide flags. It calls block-group helpers, transaction APIs, root-tree/global-root APIs, extent-root lookup, ctree path/search/item mutation helpers, and accessors for free-space info flags/counts.

It uses `btrfs_add_new_free_space()` to populate the in-memory block-group free-space cache during loading. It also relies on `struct btrfs_block_group` fields for thresholds, `using_free_space_bitmaps` cache state, `free_space_lock`, runtime flags, start/length, global root id, and block-group cache tree linkage.

## Integration Points

- Extent allocation/free paths update the free-space tree through add/remove hooks when `FREE_SPACE_TREE` is enabled.
- Block-group creation and deletion call `btrfs_add_block_group_free_space()` and `btrfs_remove_block_group_free_space()`.
- Mount-time block-group caching can use `btrfs_load_free_space_tree()` instead of scanning the extent tree.
- Feature management uses `btrfs_set_fs_compat_ro()` and `btrfs_clear_fs_compat_ro()` from `fs.h`/`fs.c`.
- Extent tree v2 integration changes free-space root lookup by block-group global root id.
- Sanity tests can call internal add/remove/convert/test-bit routines when `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` is enabled.

## Risks

- The free-space info extent count is the consistency anchor. Incorrect count updates can trigger bad format conversion decisions or load-time `-EIO`.
- Bitmap conversion uses temporary allocations under transaction context and explicitly enters NOFS allocation mode. Allocation failure currently returns `0` in the conversion helpers, which means callers need to tolerate conversion not happening.
- Mutation assumes ranges are fully inside the block group and, for removal, inside existing free-space representation. Violations hit assertions, warnings, aborts, or tree corruption errors.
- The add/remove paths abort transactions on many structural errors because free-space tree inconsistency is filesystem metadata inconsistency.
- Rebuild interacts with pending block-group creation. Runtime flags such as `BLOCK_GROUP_FLAG_FREE_SPACE_ADDED` prevent duplicate population.
- `btrfs_load_free_space_tree()` intentionally skips locking and reads the commit root to avoid deadlocks; using it on non-committed or untrusted state would be unsafe.
- Extent tree v2 has multiple free-space roots, so orphan cleanup is skipped because global cleanup is not straightforward.

## Test/Build Signals

- Public APIs compile with normal Btrfs builds; internal helpers become visible to sanity tests under `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.
- Runtime validation checks include missing info item warnings, unexpected key type `-EUCLEAN`, incorrect extent counts, and transaction aborts on failed metadata mutation.
- Successful free-space tree creation sets both `FREE_SPACE_TREE` and `FREE_SPACE_TREE_VALID` compat-ro feature bits and clears `BTRFS_FS_FREE_SPACE_TREE_UNTRUSTED` after commit.
- Successful loading adds expected extents to the in-memory block-group cache and wakes caching waiters after enough space is discovered.
