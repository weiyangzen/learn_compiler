# Research: sources/linux/fs/xfs/scrub/tempexch.h

## Purpose
This header declares the temporary-file exchange interface used by online repair code to atomically swap rebuilt metadata contents into a live metadata inode.

## Important APIs/data structures
`struct xrep_tempexch` wraps `struct xfs_exchmaps_req`, the core exchange-mapping request. Declared functions are `xrep_tempexch_trans_reserve`, `xrep_tempexch_trans_alloc`, and `xrep_tempexch_contents`, all available only under `CONFIG_XFS_ONLINE_REPAIR`.

## Control flow
Callers either reserve more resources in an existing transaction with both inodes already locked and joined, or allocate a fresh transaction that estimates exchange cost, locks both inodes, joins them, and reserves quota. After that, `xrep_tempexch_contents` performs the mapping exchange and finishes deferred work.

## Dependencies
The interface depends on `struct xfs_scrub`, fork identifiers such as `XFS_DATA_FORK` and `XFS_ATTR_FORK`, file offsets/block counts, and XFS exchange-mapping infrastructure. The implementation is in `tempfile.c`.

## Integration points
Realtime summary and symlink repair use this abstraction to commit rebuilt temp file contents. Other repair code can reuse the same request wrapper for regular or attribute fork exchanges.

## Risks
The caller must satisfy the locking and transaction preconditions documented by the implementation; this header exposes no type-level enforcement. The wrapper is repair-only, so disabled repair builds must not call it.

## Test/build signals
Build signals are controlled by `CONFIG_XFS_ONLINE_REPAIR`. Runtime signals come from successful exchange-range repairs and absence of quota/reservation failures in callers that use either reserve or allocate paths.
