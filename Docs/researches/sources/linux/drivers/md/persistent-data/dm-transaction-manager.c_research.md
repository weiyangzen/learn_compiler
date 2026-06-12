# Research: sources/linux/drivers/md/persistent-data/dm-transaction-manager.c

## Purpose
This file implements transaction-scoped copy-on-write for persistent metadata. It coordinates the block manager and space map, tracks blocks already shadowed in the current transaction, supports non-blocking read clones, and provides two-phase commit.

## Important APIs/data structures
`prefetch_set` records cache misses for non-blocking clones. `shadow_info` and hash buckets track shadowed blocks. `struct dm_transaction_manager` stores clone state, block manager, space map, shadow table, and prefetch state. Exports include create/open with space map, destroy, pre-commit, commit, new block, shadow block, read lock, refcount operations, run coalescing, reference lookup, sharing test, and prefetch issue.

## Control flow
Mutations allocate new blocks through the space map, shadow old blocks if needed, and avoid repeated shadowing within a transaction. `dm_tm_pre_commit` commits the space map and flushes metadata; `dm_tm_commit` clears the shadow table, unlocks the superblock, and flushes again. Non-blocking clones use try-lock reads and queue misses for prefetch.

## Dependencies
It depends on transaction, space-map, disk/metadata space-map, and internal hash headers plus mutex, rbtree, hash, and device-mapper utilities.

## Integration points
Btrees, arrays, and space maps rely on this layer for immutable update semantics. `dm_tm_create_with_sm` ties the recursive metadata-space-map cycle.

## Risks
Void refcount operations BUG on clone use. Shadow-table allocation can fail silently, causing safe but extra shadowing. Commit ordering is critical for superblock consistency.

## Test/build signals
Tests should cover two-phase commit, shadow reuse, shared-block child increments, clone `-EWOULDBLOCK` paths, prefetch issuance, and create/open with metadata space maps.
