# Research: sources/linux/fs/btrfs/tests/qgroup-tests.c

## Purpose

This file implements Btrfs self-tests for quota group accounting over extent ownership changes. It builds a dummy extent tree and dummy filesystem roots, creates qgroups, manually mutates extent references, and verifies that `btrfs_qgroup_account_extent()` updates referenced and exclusive byte counters as expected.

## Important APIs/Data Structures

- `btrfs_test_qgroups()` is the public self-test entry point for this file. It allocates dummy `btrfs_fs_info`, extent/root objects, inserts dummy fs roots, enables quota state, then runs the qgroup scenarios.
- `insert_normal_tree_ref()`, `add_tree_ref()`, `remove_extent_item()`, and `remove_extent_ref()` are local helpers that synthesize or mutate extent-tree items and explicit backref keys.
- `test_no_shared_qgroup()` checks the single-owner add/remove accounting path.
- `test_multiple_refs()` checks shared ownership between `BTRFS_FS_TREE_OBJECTID` and `BTRFS_FIRST_FREE_OBJECTID`, then verifies exclusive-count transitions after one ref is removed.
- The important structures are `struct btrfs_trans_handle`, `struct btrfs_backref_walk_ctx`, `struct ulist`, `struct btrfs_extent_item`, `struct btrfs_extent_inline_ref`, and `struct btrfs_tree_block_info`.

## Control Flow

- `btrfs_test_qgroups()` allocates a dummy filesystem, creates an extent root, installs it as `tree_root` and `quota_root`, sets `BTRFS_FS_QUOTA_ENABLED`, creates an empty leaf, and registers two dummy fs roots.
- Each scenario initializes a dummy transaction, calls `btrfs_create_qgroup()`, gathers old roots with `btrfs_find_all_roots()`, mutates the extent tree, gathers new roots, and passes both root lists to `btrfs_qgroup_account_extent()`.
- `test_no_shared_qgroup()` inserts one tree-block ref for the fs tree, expects referenced and exclusive counts to become `nodesize`, then removes the extent item and expects both counters to return to zero.
- `test_multiple_refs()` first accounts one owner, then adds a second tree ref and expects both qgroups to have referenced bytes but zero exclusive bytes. Removing the second ref should restore exclusivity to the original owner and clear the second qgroup.
- Failure paths report through `test_err()`/`test_std_err()` and return negative errno-style values. `btrfs_qgroup_account_extent()` takes ownership of the ulist arguments on success, so the test clears local pointers after calls that may free them.

## Dependencies

- The file includes Btrfs test scaffolding plus internal quota, backref, ctree, transaction, disk I/O, fs, and accessor headers.
- It depends on dummy allocation helpers such as `btrfs_alloc_dummy_fs_info()`, `btrfs_alloc_dummy_root()`, `alloc_test_extent_buffer()`, `btrfs_init_dummy_trans()`, and cleanup helpers for roots/fs_info.
- It calls internal tree APIs including `btrfs_insert_empty_item()`, `btrfs_search_slot()`, `btrfs_del_item()`, `btrfs_release_path()`, and item accessor setters.
- The accounting checks depend on `btrfs_find_all_roots()`, `btrfs_qgroup_account_extent()`, `btrfs_create_qgroup()`, and `btrfs_verify_qgroup_counts()`.

## Integration Points

- This is part of the in-kernel Btrfs self-test suite and is invoked through the Btrfs test harness, not through normal mount-time filesystem operation.
- The helpers intentionally bypass the full delayed-ref pipeline and call qgroup accounting directly because the dummy transaction cannot reproduce full live transaction machinery.
- The test setup emulates enough of the root registry for backref walking and qgroup lookup paths to run against a synthetic extent tree.
- The file is a consumer of the transaction API only through dummy `struct btrfs_trans_handle` initialization and direct calls into qgroup/tree helpers.

## Risks

- The tests rely on hand-built extent items and backref keys; if on-disk extent item layout or reference ordering rules change, the synthetic setup can drift from production behavior.
- The dummy transaction path does not exercise delayed refs, concurrency, transaction commit, or real qgroup rescan behavior.
- Some cleanup paths free `old_roots` manually while successful `btrfs_qgroup_account_extent()` calls free the ulists themselves; changing ownership rules would make the test fragile.
- The test uses `nodesize` as the bytenr to avoid bytenr zero, so it covers accounting transitions rather than broad address-space edge cases.

## Test/Build Signals

- Build signal: the file must compile with the Btrfs self-test configuration and internal headers, including accessors for extent and tree block fields.
- Runtime success signal: `btrfs_test_qgroups()` returns 0 after both qgroup scenarios.
- Runtime failure signals are explicit `test_err()` messages for root discovery, qgroup creation/accounting, extent ref mutation, or count mismatches.
- Coverage signal: the file exercises no-shared, shared, and unshared transitions for qgroup referenced/exclusive accounting, but not delayed-ref replay or full transaction commit.
