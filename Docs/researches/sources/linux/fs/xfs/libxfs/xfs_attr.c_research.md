# Research: sources/linux/fs/xfs/libxfs/xfs_attr.c

## Purpose

This file implements the high-level XFS extended attribute get, set, replace, and remove paths. It chooses between shortform in-inode attributes, single-leaf attribute blocks, and node-format attribute btrees, and coordinates delayed attribute operations that may require transaction rolls for block allocation, remote value IO, tree splits, and tree joins.

## Important APIs/Data Structures

- `xfs_attr_get` and `xfs_attr_get_ilocked` are the retrieval entry points. They initialize `xfs_da_args`, lock/read the attr fork as needed, and dispatch to shortform, leaf, or node lookup.
- `xfs_attr_set` is the main update entry point for remove, upsert, create, and replace operations. It computes reservation needs, adds an attr fork if missing, starts a transaction, performs existence lookup, and either performs a shortform shortcut or queues an attr defer item.
- `xfs_attr_set_iter` is the delayed-operation state machine. It consumes `struct xfs_attr_intent` and advances `enum xfs_delattr_state` through shortform, leaf, node, remote allocation, replace, remote removal, and final attr entry removal states.
- `xfs_attr_lookup` performs existence checks and returns `-EEXIST` or `-ENOATTR`, using shortform scanning, leaf lookup, or `xfs_da3_node_lookup_int`.
- `xfs_attr_calc_size` and `xfs_attr_set_resv` compute metadata and log reservation requirements, including extra remote-value blocks and extent-add reservations.
- `xfs_attr_hashname`, `xfs_attr_hashval`, and `xfs_attr_namecheck` define namespace-sensitive hashing and name validation. Parent pointer attributes use `xfs_parent_hashattr` and `xfs_parent_namecheck`.
- `xfs_attr_intent_cache` is a slab cache for delayed attribute intent objects.

## Control Flow

Reads flow through `xfs_attr_get`, which rejects shutdown filesystems, initializes hash/geometry/fork fields, takes an attr-map shared lock, and calls `xfs_attr_get_ilocked`. The ilocked path checks whether an attr fork exists, reads extents so `xfs_attr_is_leaf` can classify the fork, then dispatches to shortform get, leaf get, or node get.

Updates flow through `xfs_attr_set`. For create, upsert, and replace, it calculates whether the new value is local to a leaf entry or remote, creates an attr fork if needed, and reserves enough transaction space. It then looks up the target name. Existing names lead to remove or replace paths; missing names lead to add paths unless the operation requires prior existence.

Shortform operations may bypass the deferred intent path via `xfs_attr_setname`, `xfs_attr_removename`, or `xfs_attr_replacename` when the inode already has a shortform attr fork and no remote blocks are required. If a shortform add does not fit, the code converts to leaf format and continues through the deferred machinery.

Delayed updates are driven by `xfs_attr_set_iter`. The state machine starts in a format-specific add or remove state, may allocate and write remote blocks, may flip `XFS_ATTR_INCOMPLETE` flags for atomic replace, and may remove old remote blocks and attr entries. Remote block removal can return `-EAGAIN` so the caller can roll the transaction and reenter.

## Dependencies

This file depends on XFS inode, transaction, bmap, da-btree, defer, quota, trace, xattr, parent pointer, and attr item support. It calls into `xfs_attr_leaf.c` for leaf and shortform transformations, into `xfs_attr_remote.c` for remote value allocation, IO, invalidation, and removal, and into generic da-btree helpers for node lookup, split, join, hash repair, and state management.

## Integration Points

The file is the bridge between VFS-facing xattr semantics and lower-level XFS attr fork storage. It integrates with transaction reservation and commit code, inode locking and timestamp updates, attr intent logging/recovery, parent pointer attrs, attr fork creation via bmap, and filesystem health marking when corrupted attr structures are detected by lower layers.

## Risks

The highest-risk behavior is the delayed replace/remove state machine: correctness depends on keeping `args->blkno/index/rmtblk*` and secondary `blkno2/index2/rmtblk*2` fields aligned across splits, transaction rolls, and incomplete-flag flips. Remote values are also risky because metadata is logged while remote value contents are synchronously written outside the log. Format conversion between shortform, leaf, and node must preserve visibility rules during crashes. Parent pointer replacement is special because both name and value participate in matching and hashing.

## Test/Build Signals

Useful signals include successful XFS builds with attr, parent pointer, CRC, and debug assertions enabled; xfstests covering create, replace, remove, list/get, shortform-to-leaf conversion, leaf-to-node conversion, remote values near `ATTR_MAX_VALUELEN`, crash recovery of logged attrs, and parent pointer updates. Runtime tracepoints named for `xfs_attr_*` paths can confirm expected state transitions.
