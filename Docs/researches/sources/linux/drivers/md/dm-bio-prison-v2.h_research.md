# Research: sources/linux/drivers/md/dm-bio-prison-v2.h

## Purpose
`dm-bio-prison-v2.h` declares the level-aware DM bio prison v2 API. It documents shared bio locks, exclusive locks, quiescing, promotion, and unlock semantics for block-range cells.

## Important APIs/data structures
Public data structures include opaque `struct dm_bio_prison_v2`, `struct dm_cell_key_v2`, and concrete `struct dm_bio_prison_cell_v2`. The cell stores `exclusive_lock`, `exclusive_level`, `shared_count`, optional `quiesce_continuation`, an RB node, key, and detained bio list.

Declared APIs include module-level `dm_bio_prison_init_v2()`/`dm_bio_prison_exit_v2()`, prison create/destroy, cell alloc/free, shared lock `dm_cell_get_v2()`/`dm_cell_put_v2()`, exclusive lock `dm_cell_lock_v2()`, quiesce `dm_cell_quiesce_v2()`, promotion `dm_cell_lock_promote_v2()`, and unlock `dm_cell_unlock_v2()`.

## Control flow
Callers create a prison with a workqueue, allocate a preallocated cell, then request either shared or exclusive access for a key range. Shared access may be granted immediately or the bio may be detained for the exclusive holder. Exclusive lock acquisition returns negative errors, `0` for locked without quiesce, or `1` when existing shared users must quiesce. After quiescing, callers can queue a continuation. Unlock returns detained bios and indicates whether the caller regained ownership of the cell and should free it.

## Dependencies
The header depends on DM persistent-data and thin metadata types for block and thin-device IDs, and kernel bio, RB tree, and workqueue definitions.

## Integration points
The implementation is in `dm-bio-prison-v2.c`, with module lifecycle invoked from v1's combined module. DM thin and related targets can use v2 where shared/exclusive lock levels are needed instead of v1's holder/inmate model.

## Risks
The exposed cell structure is treated as opaque by convention but visible so callers can manage allocation; mutating fields directly can break prison invariants. The comments define nuanced return-value ownership and quiesce rules, so caller mistakes can leak cells, double-free cells, or lose detained bios. Lock levels are central to correctness and must be chosen consistently by callers.

## Test/build signals
Build coverage should include callers using every declared path with `struct workqueue_struct`. Runtime signals include correct grant/deny behavior for shared locks, `-EBUSY` for conflicting exclusive locks, quiesce continuation execution, promotion return values, and complete detained-bio return during unlock.
