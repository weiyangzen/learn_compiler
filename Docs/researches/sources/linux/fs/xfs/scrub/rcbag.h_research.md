# Research: sources/linux/fs/xfs/scrub/rcbag.h

## Purpose
This header declares the public refcount bag interface used by scrub/repair code that needs an in-memory multiset of reverse mappings.

## Important APIs/Data Structures
It forward-declares `struct rcbag` and exposes initialization, freeing, add, count, next-edge, remove-ending-at, and dump functions. The API accepts `struct xfs_rmap_irec` for additions and uses transactions for in-memory btree updates.

## Control Flow
The header contains declarations only. Callers initialize a bag, add rmaps, query transition edges, remove finished records, and free the bag.

## Dependencies
The API depends on XFS mount, buftarg, transaction, and rmap record types. Implementation depends on `rcbag_btree.h`.

## Integration Points
The interface is intended for refcount reconstruction code that scans reverse mappings and needs to track currently overlapping records.

## Risks
Callers must pass transactions consistently and must not use a freed bag pointer; `rcbag_free` nulls the caller's pointer to reduce this risk.

## Test/Build Signals
Compile-time signal is successful linkage with `rcbag.c` and in-memory btree support. Runtime signals are negative errno returns from each operation.
