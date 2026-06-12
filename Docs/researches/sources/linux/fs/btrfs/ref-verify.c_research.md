# Research: sources/linux/fs/btrfs/ref-verify.c

## Purpose
This file implements Btrfs debug reference verification. It builds an in-memory rb-tree model of extent references from the on-disk extent tree, mirrors delayed-reference add/drop operations into that model, and disables `REF_VERIFY` after dumping diagnostic history when it detects impossible reference transitions.

## Important APIs/Data Structures
- Public APIs are `btrfs_build_ref_tree`, `btrfs_ref_tree_mod`, `btrfs_free_ref_cache`, and `btrfs_free_ref_tree_range`.
- `struct block_entry` is the top-level verifier record for one extent bytenr. It tracks bytenr, length, total refs, metadata/data classification, whether the record came from disk, per-root refs, detailed refs, and action history.
- `struct root_entry` tracks direct refs per root objectid for a block.
- `struct ref_entry` models one expected extent reference tuple: ref root, parent, owner, offset, and ref count.
- `struct ref_action` records a delayed-reference action plus root context and, when stacktrace support is enabled, a short stack trace.
- Rb-tree comparators and insertion helpers keep block entries keyed by bytenr, root entries by root objectid, and ref entries by the full reference tuple.

## Control Flow
`btrfs_build_ref_tree()` runs at mount when `REF_VERIFY` is enabled. It opens the extent root, reads and locks the root node, then uses `walk_down_tree()` and `walk_up_tree()` to traverse every leaf. `process_leaf()` recognizes extent items, metadata items, tree-block refs, shared block refs, extent data refs, and shared data refs. Inline refs are parsed by `process_extent_item()`. Each discovered on-disk reference feeds `add_tree_block()`, `add_extent_data_ref()`, or `add_shared_data_ref()`, which update `fs_info->block_tree` under `ref_verify_lock`.

`btrfs_ref_tree_mod()` is called for delayed-reference mutations. It first exits unless `REF_VERIFY` is active. It converts the generic delayed ref into a verifier `ref_entry`, allocates a `ref_action`, saves diagnostic context, and then either handles a new extent allocation (`BTRFS_ADD_DELAYED_EXTENT`) or looks up an existing block entry for add/drop ref actions. It rejects reallocating a still-referenced block, dropping nonexistent refs, dropping from zero total refs, and adding duplicate metadata refs. Successful updates adjust the per-ref count, per-root count, total block count, and append the action history.

On verifier failure, `btrfs_ref_tree_mod()` frees the verifier cache and clears the `REF_VERIFY` mount option so future operations do not continue using a compromised model. `dump_block_entry()` and `dump_ref_action()` print the current model and action history to help identify the caller sequence.

`btrfs_free_ref_tree_range()` removes verifier entries inside a block-group range and warns about entries overlapping the range boundary. `btrfs_free_ref_cache()` tears down the entire rb-tree during cleanup.

## Dependencies
This file depends on Linux scheduler, stacktrace, rb-tree, list, spinlock, and allocation primitives. Btrfs dependencies include extent-tree item formats and accessors, tree locking and extent-buffer traversal, delayed-reference action/type definitions, mount option helpers, filesystem root lookup, and logging helpers.

## Integration Points
- Mount-time extent-root scanning seeds the verifier from committed on-disk reference state.
- Delayed-reference mutation paths call `btrfs_ref_tree_mod()` with `struct btrfs_ref` so the verifier sees allocation, add-ref, and drop-ref operations as they happen.
- Block-group removal or cleanup calls `btrfs_free_ref_tree_range()` to forget verifier records for removed physical ranges.
- Diagnostic output integrates with Btrfs error logging and optional kernel stacktrace support.

## Risks
- This is debug-only instrumentation, but it is stateful and allocation-heavy. ENOMEM or parser errors disable verification for the mount.
- The verifier must exactly mirror extent-reference semantics. Shared refs, direct refs, metadata refs, data refs, owner refs, and simple-quota owner refs have different tuple fields and counting behavior.
- `add_block_entry()` returns with `ref_verify_lock` held on success, so callers must consistently unlock; this convention is easy to break.
- The action history is retained until unmount or reallocation cleanup, which is useful diagnostically but increases memory use on active filesystems.
- A verifier bug can produce false corruption reports and disable `REF_VERIFY`, but it should not affect non-debug builds or mounts without the option.

## Test/Build Signals
- Build signals include `CONFIG_BTRFS_DEBUG` compiling this file with all referenced `btrfs_fs_info` verifier fields and delayed-ref definitions.
- Mount tests with `REF_VERIFY` should successfully scan extent roots containing metadata refs, data refs, shared refs, and separate ref-key items.
- Mutation tests should cover extent allocation, data extent sharing/dropping, tree block refs, snapshot/shared refs, and block reuse after references reach zero.
- Negative debug tests can inject inconsistent drop/add sequences and should produce `ref-verify` dumps, free the cache, and clear the mount option.
- Cleanup tests should remove block-group ranges and verify entries inside the range are freed while overlap warnings are emitted for inconsistent boundaries.
