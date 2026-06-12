# Research: sources/linux/fs/btrfs/tests/free-space-tree-tests.c

## Purpose
This file tests the on-disk free-space tree manipulation logic using dummy roots and block groups. It verifies add/remove/merge behavior in both extent-item and bitmap-item formats.

## Important APIs/data structures
The public entry point is `btrfs_test_free_space_tree(u32 sectorsize, u32 nodesize)`. Local types and helpers include `struct free_space_extent`, `__check_free_space_extents()`, `check_free_space_extents()`, individual scenario functions for remove and merge behavior, `run_test()`, and `run_test_both_formats()`.

## Control flow
`run_test()` creates dummy fs info, a free-space-tree root, a dummy leaf, a dummy block group, and a dummy transaction. It adds full block-group free space, optionally converts the representation to bitmaps, executes one scenario, removes block-group free-space items, and verifies no tree items remain. `check_free_space_extents()` validates the current format, then converts to the opposite format and validates again. The entry point runs empty, remove-all, remove-beginning, remove-end, remove-middle, merge-left, merge-right, merge-both, and merge-none scenarios for both sectorsize alignment and large bitmap alignment.

## Dependencies
The tests depend on free-space tree production functions including `btrfs_add_block_group_free_space()`, `btrfs_remove_block_group_free_space()`, `__btrfs_add_to_free_space_tree()`, `__btrfs_remove_from_free_space_tree()`, bitmap/extent conversion helpers, and free-space bit testing. They use Btrfs ctree accessors and dummy fs/root/block-group setup.

## Integration points
The free-space tree is the persistent counterpart of free-space tracking. These tests verify that tree mutations preserve equivalent logical free-space ranges across extent and bitmap encodings, which matters for mount-time reconstruction and allocation consistency.

## Risks
The tests use a single dummy leaf and a small synthetic block group, so they do not cover tree height growth, balancing, or multi-leaf paths. Expected extents are exact and must change if representation semantics intentionally change. Bitmap alignment intentionally stresses extent-buffer bitmap handling.

## Test/build signals
Success is zero return from `btrfs_test_free_space_tree()`. The test logs which scenario failed, format, sectorsize, nodesize, and alignment. It also detects leftover free-space tree items after block-group free-space removal.
