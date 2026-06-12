# Research: sources/linux/drivers/md/persistent-data/dm-space-map-disk.c

## Purpose
This file implements the public `dm_space_map` interface for ordinary disk space maps. It wraps `ll_disk` and maintains an old committed copy to avoid allocating blocks that were free only in the current transaction.

## Important APIs/data structures
`struct sm_disk` embeds `dm_space_map`, current `ll`, committed `old_ll`, allocation search cursor `begin`, and `nr_allocated_this_transaction`. The `ops` table implements destroy, extend, count queries, refcount mutation, allocation, commit, root sizing, and root copy.

## Control flow
Create/open initializes the low-level disk space map and commits it to seed `old_ll`. New allocation searches for a block free in both `old_ll` and current `ll`, then increments its count. Commit flushes low-level index changes and copies current `ll` into `old_ll`.

## Dependencies
It depends on `dm-space-map-common.h`, `dm-space-map-disk.h`, `dm-space-map.h`, and `dm-transaction-manager.h`.

## Integration points
The transaction-manager bootstrap path can use disk space maps where metadata roots are stored externally. The serialized root uses `disk_sm_root` from the common layer.

## Risks
Free-space reporting subtracts allocations made in the active transaction from committed free space. Incorrect `old_ll` handling could allocate rollback-unsafe blocks. There is no threshold callback implementation for this variant.

## Test/build signals
Tests should cover create/open, allocation wraparound, old/current free intersection, commit resetting transaction allocation count, root copy size checks, and `-ENOSPC` behavior.
