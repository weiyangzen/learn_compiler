# Research: sources/linux/fs/btrfs/free-space-tree.h

## Purpose

`free-space-tree.h` declares the public interface and bitmap sizing constants for Btrfs free-space tree support. The free-space tree is an on-disk metadata tree that records block-group free space as extent items or bitmap items and is used for persistent, mount-time free-space reconstruction.

## Important APIs/Data Structures

- `BTRFS_FREE_SPACE_BITMAP_SIZE` defines the default bitmap item payload size as 256 bytes.
- `BTRFS_FREE_SPACE_BITMAP_BITS` converts that payload size to the number of addressable bits.
- `btrfs_set_free_space_tree_thresholds()` computes block-group thresholds for switching between extent and bitmap representations.
- Lifecycle functions: `btrfs_create_free_space_tree()`, `btrfs_delete_free_space_tree()`, and `btrfs_rebuild_free_space_tree()`.
- Loading and block-group integration: `btrfs_load_free_space_tree()`, `btrfs_add_block_group_free_space()`, and `btrfs_remove_block_group_free_space()`.
- Mutation functions: `btrfs_add_to_free_space_tree()` and `btrfs_remove_from_free_space_tree()`.
- Cleanup and lookup: `btrfs_delete_orphan_free_space_entries()`, `btrfs_search_free_space_info()`, and `btrfs_free_space_root()`.
- Test-only declarations expose internal add/remove, conversion, and bitmap test helpers under `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.

## Control Flow

The header supports a lifecycle where mount or feature-enable code creates or rebuilds the tree, block-group creation inserts a free-space info item and initial full-range free-space records, allocation/freeing updates records through add/remove functions, and block-group caching reloads committed tree data through `btrfs_load_free_space_tree()`. Feature disable or cleanup code deletes the tree and root item through `btrfs_delete_free_space_tree()`.

The bitmap constants guide implementation code in determining how much logical block-group space one bitmap item covers: bitmap bits multiplied by sectorsize. Threshold setup decides when a block group should use compact bitmap records instead of many extent items.

## Dependencies

The header includes `<linux/bits.h>` for `BITS_PER_BYTE` and forward declares `btrfs_caching_control`, `btrfs_fs_info`, `btrfs_path`, `btrfs_block_group`, and `btrfs_trans_handle`. It relies on on-disk free-space item structures and Btrfs root structures declared elsewhere, but avoids including the full ctree headers directly.

## Integration Points

- `free-space-tree.c` implements every declared function.
- Block-group caching code passes `struct btrfs_caching_control` into `btrfs_load_free_space_tree()`.
- Extent allocation and free paths call add/remove functions when the free-space tree feature is active.
- Block-group management code calls block-group add/remove free-space functions.
- Feature and root management code uses create/delete/rebuild functions.
- Sanity-test code can include this header to reach internal helpers when configured.

## Risks

- The header exposes high-level mutation functions that silently no-op when the feature is disabled in the implementation; callers still need correct feature-state assumptions.
- Bitmap item size is fixed by this contract, while the final bitmap in a block group may be shorter. Consumers must not assume every existing bitmap item has the default full length.
- Test-only helpers bypass normal visibility boundaries and should remain limited to sanity tests.
- Root selection can differ with extent tree v2, so callers should use `btrfs_free_space_root()` rather than assuming a single global root.

## Test/Build Signals

- Build coverage validates the constants and prototypes across normal and sanity-test configurations.
- Runtime success is visible when free-space tree feature bits can be set, block groups can load free-space data from committed tree items, and add/remove hooks keep extent counts consistent.
- Sanity tests can validate bitmap conversion, extent conversion, bit testing, and internal add/remove behavior through the conditional exports.
