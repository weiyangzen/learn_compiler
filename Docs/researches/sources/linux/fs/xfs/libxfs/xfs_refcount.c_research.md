# Research: sources/linux/fs/xfs/libxfs/xfs_refcount.c

## Purpose
`xfs_refcount.c` implements the high-level refcount btree operations used by XFS reflink and CoW staging. It looks up, validates, inserts, deletes, splits, merges, and adjusts refcount records for shared extents, and it records temporary CoW allocations as refcount-domain records that can be recovered after a crash.

## Important APIs and Data Structures
- `xfs_refcount_lookup_le`, `xfs_refcount_lookup_ge`, and `xfs_refcount_lookup_eq` prepare `cur->bc_rec.rc` and delegate to generic btree lookup.
- `xfs_refcount_btrec_to_irec`, `xfs_refcount_check_irec`, `xfs_rtrefcount_check_irec`, and `xfs_refcount_get_rec` convert and validate records before callers act on them.
- `xfs_refcount_insert`, `xfs_refcount_update`, and `xfs_refcount_delete` are the primitive record mutations.
- `xfs_refcount_finish_one` and `xfs_rtrefcount_finish_one` process deferred refcount intents for AG and realtime-group domains.
- `xfs_refcount_increase_extent`, `xfs_refcount_decrease_extent`, `xfs_refcount_alloc_cow_extent`, and `xfs_refcount_free_cow_extent` enqueue intent items.
- `struct xfs_refcount_irec` is the in-core refcount record. `struct xfs_refcount_intent` is allocated from `xfs_refcount_intent_cache` and later consumed by finish routines. `struct xfs_refcount_recovery` tracks leftover CoW staging records during mount-time cleanup.

## Control Flow
Shared-refcount adjustment starts in a deferred intent. `xfs_refcount_finish_one` creates or reuses a refcount btree cursor for the target AG, then calls `xfs_refcount_adjust` for increase/decrease requests. The adjustment path first splits any record crossing the start or end boundary, tries to merge with matching neighbor records, and finally walks the middle range in `xfs_refcount_adjust_extents` to insert implied refcount-one gaps, update existing records, delete records that drop to one, or schedule block frees if a decrement reaches zero.

CoW staging uses the same btree but a different record domain. `__xfs_refcount_cow_alloc` and `__xfs_refcount_cow_free` call `xfs_refcount_adjust_cow`, which splits and merges CoW records and then either inserts a refcount-one reservation or removes the exact reservation record. `xfs_refcount_recover_cow_leftovers` queries all CoW-domain records, stores them in a temporary list, cancels the read transaction, then frees each leftover reservation and its blocks in separate write transactions.

## Dependencies
This file depends heavily on generic btree cursor operations, AG/realtime group helpers, transaction APIs, allocation/free scheduling, tracepoints, error injection, and the refcount and rmap headers in this work item. The CoW allocation/free wrappers also call `xfs_rmap_alloc_extent` and `xfs_rmap_free_extent` so that reverse mappings track CoW-owned blocks.

## Integration Points
The file integrates with deferred operation processing through `xfs_refcount_defer_add`, with the per-AG refcount btree cursor from `xfs_refcount_btree.c`, and with realtime refcount cursors through the realtime btree path. It updates AG or realtime health state through btree sick marking, queues frees through `xfs_free_extent_later`, and exposes query helpers used by scrub/repair-style callers through `xfs_refcount_query_range` and `xfs_refcount_has_records`.

## Risks
The core risk is transaction reservation exhaustion while a fragmented range causes many record shape changes; `xfs_refcount_still_have_space` is deliberately conservative and can force continuation intents. Boundary splitting and merging must preserve the invariant that shared-domain records have refcount at least two, while CoW-domain records have refcount exactly one. Corruption checks are numerous because an incorrect cursor position, mismatched domain, overflowed extent length, or invalid group extent can lead to silent space-accounting corruption. CoW recovery is also sensitive to lock ordering and intentionally gathers records in an empty transaction before freeing them later.

## Test and Build Signals
Build coverage requires reflink-enabled XFS code, realtime reflink paths for `xfs_rtrefcount_finish_one`, and the refcount intent cache init/destroy functions. Useful behavioral tests would exercise shared extent increment/decrement across holes, left/right/center merge cases, continuation due to limited transaction space, CoW staging insert/delete, and recovery of leftover CoW-domain records after simulated interruption. Error-injection tags such as `XFS_ERRTAG_REFCOUNT_FINISH_ONE` and `XFS_ERRTAG_REFCOUNT_CONTINUE_UPDATE` provide negative-path signals.
