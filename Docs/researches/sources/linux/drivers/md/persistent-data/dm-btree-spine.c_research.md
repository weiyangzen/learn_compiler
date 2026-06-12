# Research: sources/linux/drivers/md/persistent-data/dm-btree-spine.c

## Purpose
This file implements btree node validation and traversal spines. Spines hold a small rolling window of locked nodes for read-only traversal or copy-on-write mutation.

## Important APIs/data structures
`btree_node_validator` prepares and checks checksums, physical block numbers, node capacity, entry count, and flags. `ro_spine` tracks up to two read-locked nodes. `shadow_spine` tracks shadowed mutable nodes and the new root. Helper APIs include `bn_read_lock`, `new_block`, `unlock_block`, `ro_step`, `shadow_step`, `shadow_current`, `shadow_parent`, and `shadow_root`.

## Control flow
Read-only traversal uses `ro_step`, unlocking the older node once two nodes are held. Mutating traversal uses `shadow_step`, which calls `dm_tm_shadow_block`; if a shared block is copied, children are refcount-incremented. Validators calculate checksums before writeback and validate on read.

## Dependencies
It depends on `dm-btree-internal.h`, `dm-transaction-manager.h`, and the block manager checksum and block-location APIs.

## Integration points
The btree core and deletion files use these spines for all node traversal. Space-map code uses the exported validator indirectly through btree operations.

## Risks
Incorrect spine use can unlock the wrong node or fail to patch parent pointers after shadowing. Validator failures return corruption-style errors such as `-ENOTBLK` or `-EILSEQ`.

## Test/build signals
Tests should cover checksum mismatch, block-number mismatch, invalid flags, read traversal lock release, shadow traversal root changes, and child refcount increments on shared shadows.
