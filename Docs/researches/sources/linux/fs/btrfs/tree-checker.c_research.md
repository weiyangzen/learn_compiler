# Research: sources/linux/fs/btrfs/tree-checker.c

## Purpose

This file implements Btrfs tree block validation for leaves, nodes, chunk items, owner checks, and parent key/level checks. It is designed to reject corrupted or unexpected on-disk metadata early, with detailed diagnostics, so later Btrfs code can rely on basic item layout, key ordering, alignment, feature compatibility, and per-item invariants.

## Important APIs/Data Structures

- Public validation APIs are `btrfs_check_leaf()`, `btrfs_check_node()`, `btrfs_check_chunk_valid()`, `btrfs_check_eb_owner()`, and `btrfs_verify_level_key()`.
- `__btrfs_check_leaf()` and `__btrfs_check_node()` return detailed `enum btrfs_tree_block_status` values for btrfs-progs-style consumers, while wrapper functions convert non-clean status to `-EUCLEAN`.
- `check_leaf_item()` dispatches item-specific validation based on key type.
- Major validators include checks for file extents, csums, directory/xattr items, inode refs/extrefs, block groups, chunks, dev items/extents, inode items, root items, extent/backref items, RAID stripe extents, remap items, and free-space tree items.
- Diagnostic helpers such as `generic_err()`, `file_extent_err()`, `dir_item_err()`, `block_group_err()`, `chunk_err()`, `dev_item_err()`, and `extent_err()` produce contextual corruption messages and page dumps.

## Control Flow

- Leaf validation first checks that the block is level 0 and has the `BTRFS_HEADER_FLAG_WRITTEN` flag, handles valid empty-leaf cases, then walks every item slot.
- For each leaf item, `__btrfs_check_leaf()` enforces strict key ordering, verifies item data offsets are contiguous and inside the leaf, checks item-data does not overlap item headers, then calls `check_leaf_item()` for semantic checks.
- `check_leaf_item()` switches on `key->type` and delegates to validators for data extents, checksums, directory entries, inode refs, block groups, chunks, devices, inodes, roots, extents/backrefs, RAID stripe tree entries, remap entries, and free-space tree entries.
- Node validation checks the written flag, valid internal level range, nonzero and bounded item count, aligned nonzero child block pointers, and ascending child keys.
- `btrfs_check_chunk_valid()` can validate both leaf chunk items and superblock system chunk-array entries. It checks logical alignment, sector size, length, stripe length, type/profile flags, mixed-group compatibility, remap compatibility, copy/parity constraints, and stripe/sub-stripe counts.
- `btrfs_check_eb_owner()` validates extent-buffer ownership against an expected root owner, with explicit skips for testing, unknown owner checks, log trees, and relocation trees.
- `btrfs_verify_level_key()` verifies an extent buffer has the expected level and, for committed blocks with a known first key, compares the actual first item/node key against the parent-provided key.

## Dependencies

- The file includes Btrfs messages, ctree, tree checker, compression, volumes, misc, fs, accessors, file item, inode item, directory item, and extent tree headers.
- It relies heavily on generated/inline Btrfs accessors for on-disk structures in `struct extent_buffer`.
- It uses kernel helpers for overflow detection, alignment, bit counting, error injection, formatted logging, and page dumps.
- Feature checks depend on superblock incompat flags such as mixed groups, skinny metadata, RAID stripe tree, remap tree, extent tree v2, and simple quota.

## Integration Points

- Read paths can call `btrfs_check_leaf()` and `btrfs_check_node()` after loading metadata blocks from disk to prevent corrupt tree data from reaching higher-level logic.
- Chunk validation is shared by leaf chunk items and superblock system chunk arrays through the `leaf == NULL` path.
- The owner and parent key/level checks integrate with tree block read validation where callers know the expected parent context.
- Error injection is enabled for `btrfs_check_leaf()` and `btrfs_check_node()`, allowing fault-injection tests to exercise metadata error handling.
- The RAID stripe tree and remap tree validators tie new metadata key types to their required incompat feature bits.

## Risks

- The checker must be strict enough to catch corruption but not so strict that it rejects valid historical or feature-dependent filesystems; several validators intentionally skip fields that are unused or historically loose.
- Many checks depend on filesystem feature flags, sectorsize, nodesize, and superblock generation. Incorrect assumptions can create false positives during mount, log replay, or mixed-version scenarios.
- Item validators must avoid reading beyond item boundaries even when metadata is corrupt; boundary checks are therefore security-critical.
- Diagnostic paths dump pages and log critical messages, so noisy or repeated corruption can be operationally expensive.
- `btrfs_verify_level_key()` skips first-key validation for blocks newer than the last committed transaction to avoid live-tree races, leaving that case to other synchronization.

## Test/Build Signals

- Build signal: this file must compile against all on-disk item accessor definitions and Btrfs feature constants.
- Runtime success signal: clean blocks return `BTRFS_TREE_BLOCK_CLEAN` from internal APIs or 0 from public wrappers.
- Runtime failure signal: corrupt metadata returns `-EUCLEAN` through wrappers and logs contextual `corrupt leaf/node` messages.
- Fault-injection signal: `ALLOW_ERROR_INJECTION()` on `btrfs_check_leaf()` and `btrfs_check_node()` allows tests to force errno returns from checker wrappers.
- Coverage targets should include malformed key order, item offset holes/overlaps, invalid chunk profiles, invalid feature-gated keys, extent ref ordering, directory item bounds, free-space bitmap sizing, and owner/parent mismatch checks.
