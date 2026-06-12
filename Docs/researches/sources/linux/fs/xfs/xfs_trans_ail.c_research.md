# Research: sources/linux/fs/xfs/xfs_trans_ail.c

## Purpose
This file implements XFS Active Item List (AIL) maintenance. The AIL is the ordered set of log items that have reached the on-disk log but still require writeback before the log tail can advance. It provides insertion, deletion, cursor traversal, tail-LSN assignment, and the `xfsaild` kernel thread that pushes dirty log items and delayed-write buffers toward stable storage.

## Important APIs/data structures
Key entry points are `xfs_trans_ail_update_bulk`, `xfs_trans_ail_insert`, `xfs_trans_ail_delete`, `xfs_ail_delete_one`, `xfs_ail_push_all_sync`, `xfs_ail_min_lsn`, `xfs_trans_ail_init`, and `xfs_trans_ail_destroy`. The core structures come from `xfs_trans_priv.h`: `struct xfs_ail`, `struct xfs_ail_cursor`, and `struct xfs_log_item`. The AIL list is sorted by `li_lsn`; item state uses flags such as `XFS_LI_IN_AIL`, `XFS_LI_FAILED`, and `XFS_LI_FLUSHING`.

## Control flow
Bulk updates gather items onto a temporary list, remove old positions when necessary, splice the list into LSN order, then call `xfs_ail_update_finish` to update the log tail and wake waiters. Cursors are linked into `ail_cursors` so deletion can mark invalidated cursor pointers with the low bit and force traversals to restart safely. `xfsaild` sleeps until AIL work exists, computes a push target based on log pressure, scans items up to that target, calls item `iop_push` callbacks or requeues failed buffers, submits delayed writes, and backs off if most items are pinned, locked, or already flushing.

## Dependencies
The file depends on the XFS log, CIL, buffer delayed-write queue, tracepoints, stats counters, errortag injection, kthreads, wait queues, spinlocks, and list primitives. It assumes log items expose `li_ops->iop_push`, stable `li_lsn` ordering under `ail_lock`, and log tail accounting through `struct xlog`.

## Integration points
Transaction commit and log item unpin paths call the AIL update/delete functions to make committed metadata eligible for writeback and to remove completed items. The log manager reads `xfs_ail_min_lsn` and the assigned tail LSN to determine reclaimable log space. Shutdown paths interact through forced shutdown checks and final delayed-write cancellation in `xfsaild`.

## Risks
The main risks are ordering bugs in the LSN-sorted list, cursor invalidation mistakes after item deletion, use-after-free after item push callbacks, and log-space stalls if pinned items do not trigger CIL flushing. Failed-buffer resubmission is particularly sensitive to reference ordering because clearing failed state too early can drop the last buffer reference.

## Test/build signals
Build signals include XFS with debug assertions and tracepoints enabled. Runtime signals include log recovery tests, fsstress with metadata pressure, forced shutdown tests, errortag `XFS_ERRTAG_LOG_ITEM_PIN`, delayed-write error injection, and checks that `xfs_ail_push_all_sync` drains the AIL during unmount or freeze.
