# Research: sources/linux/fs/btrfs/tests/delayed-refs-tests.c

## Purpose
This file validates delayed-reference creation, merging, selection ordering, and cleanup for metadata and data references. It exercises how `struct btrfs_ref` inputs become delayed ref heads and nodes.

## Important APIs/data structures
Key local structures are `struct ref_head_check` and `struct ref_node_check`, used by `validate_ref_head()` and `validate_ref_node()`. The test entry point is `btrfs_test_delayed_refs(u32 sectorsize, u32 nodesize)`. Important helpers include `simple_test()`, `simple_tests()`, `merge_tests()`, `select_delayed_refs_test()`, `delete_delayed_ref_head()`, and `delete_delayed_ref_node()`.

## Control flow
The entry point allocates dummy fs info plus a dummy transaction and transaction handle. `simple_tests()` checks one add or drop for tree, data, shared-block, and shared-data refs. `merge_tests()` runs for metadata and data refs, verifying add/drop cancellation, double-add, double-drop, positive-to-negative and negative-to-positive transitions, and merging across many roots/parents. `select_delayed_refs_test()` verifies add refs are selected before drops even when tree ordering would otherwise differ, including a case where one add is removed by merging.

## Dependencies
The file depends on transaction, delayed-ref, and extent-tree production code, plus common dummy transaction setup. It uses delayed-ref root locking, head locking, rb-tree removal, and delayed-ref refcount helpers.

## Integration points
Delayed refs are central to extent reference accounting during transactions. These tests connect the selftest harness to `btrfs_add_delayed_tree_ref()`, `btrfs_add_delayed_data_ref()`, `btrfs_select_ref_head()`, `btrfs_select_delayed_ref()`, and delayed-ref destruction.

## Risks
The tests manually delete selected nodes and heads, so they are sensitive to internal delayed-ref ownership and refcounting rules. Incorrect lock ordering in helper changes could deadlock or mask production races. The fake constants exercise logical behavior but do not model real tree updates or on-disk extent items.

## Test/build signals
Zero return from `btrfs_test_delayed_refs()` indicates success. Failures print precise mismatches for bytenr, length, ref mods, action, parent, root, type, owner, and offset. Memory allocation failure for the transaction or dummy fs info returns `-ENOMEM`.
