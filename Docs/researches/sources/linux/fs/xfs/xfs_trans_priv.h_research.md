# Research: sources/linux/fs/xfs/xfs_trans_priv.h

## Purpose
This private header defines transaction-internal interfaces and the AIL structures shared by XFS transaction and log code. It centralizes declarations for transaction item list operations, AIL traversal/update helpers, tail-LSN assignment, and architecture-sensitive LSN copying.

## Important APIs/data structures
The key data structures are `struct xfs_ail_cursor` and `struct xfs_ail`. `struct xfs_ail` owns the AIL list, cursor list, lock, push daemon task, delayed-write buffer list, empty wait queue, push target, and last-pushed LSN. Key declarations include `xfs_trans_ail_update_bulk`, `xfs_trans_ail_insert`, `xfs_ail_delete_one`, `xfs_ail_update_finish`, `xfs_trans_ail_delete`, `xfs_ail_push_all_sync`, `xfs_ail_min_lsn`, cursor functions, and `__xfs_ail_assign_tail_lsn`.

## Control flow
Callers acquire `ail_lock` before update/delete operations that are annotated to release it via `xfs_ail_update_finish`. Inline push helpers wake the AIL daemon or set `XFS_AIL_OPSTATE_PUSH_ALL` before waking it. `xfs_ail_min` returns the first sorted log item, while `xfs_trans_ail_copy_lsn` either copies directly on 64-bit systems or protects the copy with the AIL lock on narrower architectures.

## Dependencies
The header depends on Linux list, spinlock, task, wait queue, and atomic access conventions through included XFS infrastructure. It forward-declares XFS transaction/log types rather than including their full definitions.

## Integration points
`xfs_trans_ail.c` implements the AIL functions declared here; transaction commit, log item, and log tail code include this header to update or query AIL state. The cursor abstraction is the contract that makes AIL scans safe across item deletion and movement.

## Risks
Because many functions assume the caller holds `ail_lock`, misuse can corrupt the list or race cursor invalidation. The `__releases` annotations must match implementation behavior, and 32-bit LSN copying must remain protected against torn reads.

## Test/build signals
Build with sparse/lockdep annotations and 32-bit configurations to check lock release and LSN-copy behavior. Runtime validation comes from AIL push/delete stress, log tail advancement tests, and debug cursor assertions in `xfs_trans_ail.c`.
