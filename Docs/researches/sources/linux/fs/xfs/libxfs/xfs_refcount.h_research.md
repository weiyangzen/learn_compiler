# Research: sources/linux/fs/xfs/libxfs/xfs_refcount.h

## Purpose
`xfs_refcount.h` declares the public interface for refcount btree record lookup, validation, deferred refcount operations, CoW staging operations, record queries, and intent cache lifecycle. It is the contract that maps higher-level reflink and CoW code to the implementation in `xfs_refcount.c`.

## Important APIs and Data Structures
- Lookup and read APIs: `xfs_refcount_lookup_le`, `xfs_refcount_lookup_ge`, `xfs_refcount_lookup_eq`, and `xfs_refcount_get_rec`.
- Record helpers: `xfs_refcount_encode_startblock` encodes the domain in the high startblock bit, and `xfs_refcount_check_domain` enforces domain-specific refcount values.
- Deferred operation types: `enum xfs_refcount_intent_type` covers increase, decrease, CoW allocation, and CoW free operations.
- `struct xfs_refcount_intent` carries list linkage, target group, intent type, block range, and realtime status for deferred processing.
- Public mutation and query APIs include `xfs_refcount_increase_extent`, `xfs_refcount_decrease_extent`, `xfs_refcount_finish_one`, `xfs_rtrefcount_finish_one`, `xfs_refcount_find_shared`, `xfs_refcount_alloc_cow_extent`, `xfs_refcount_free_cow_extent`, `xfs_refcount_recover_cow_leftovers`, `xfs_refcount_has_records`, `xfs_refcount_insert`, and `xfs_refcount_query_range`.

## Control Flow
Callers enqueue changes with the increase/decrease or CoW allocation/free functions. Deferred processing later calls either `xfs_refcount_finish_one` for AG-backed storage or `xfs_rtrefcount_finish_one` for realtime storage. Lookup helpers position a supplied btree cursor before record retrieval or mutation, while query helpers wrap generic btree range scanning with typed `struct xfs_refcount_irec` callbacks.

## Dependencies
The header forward-declares transactions, mounts, per-AG state, btree cursors, bmbt records, refcount records, and realtime groups. It depends on refcount domain values, XFS refcount flag constants, list linkage, and generic btree record-packing types supplied by the surrounding XFS headers.

## Integration Points
This header integrates reflink extent updates with deferred intent processing and exposes typed hooks for scrub, repair, and recovery-style code to query refcount records. The intent string macro provides stable labels for logging or trace formatting, and `XFS_REFCOUNT_ITEM_OVERHEAD` communicates transaction reservation assumptions to the implementation.

## Risks
The startblock encoding helper treats any non-shared domain as CoW for low-level range-query compatibility, so callers must pass domains deliberately. The domain check is compact but critical: shared records below refcount two and CoW records not equal to one are invalid. Intent consumers must also preserve realtime-vs-AG interpretation of `ri_startblock`.

## Test and Build Signals
Compile-time signals include all declarations resolving against the btree, transaction, and realtime type definitions. Runtime coverage should verify domain encoding/decoding, shared-domain and CoW-domain validation, deferred AG and realtime finish paths, and range query callbacks.
