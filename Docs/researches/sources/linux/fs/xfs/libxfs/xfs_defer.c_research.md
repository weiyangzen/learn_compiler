# Research: sources/linux/fs/xfs/libxfs/xfs_defer.c

## Purpose
Implements XFS deferred operation processing. Deferred ops log intent items before work is finished, log done items after completion, roll transactions safely, relog old intents to keep the log tail moving, preserve held resources across rolls, support recovery capture/continuation, and manage caches for deferred work item state.

## Important APIs/Data Structures
- `xfs_defer_pending_cache` allocates `struct xfs_defer_pending` objects.
- `xfs_defer_add` attaches work items to a transaction's deferred-op list, coalescing with the last compatible pending item when possible.
- `xfs_defer_finish_one` creates done items and calls the operation type's `finish_item` callback for each work item.
- `xfs_defer_finish_noroll` and `xfs_defer_finish` drive the main intent creation, transaction rolling, relogging, and cleanup loop.
- `xfs_defer_cancel`, `xfs_defer_move`, `xfs_defer_item_pause`, and `xfs_defer_item_unpause` manage pending work lifecycle and transfer.
- `xfs_defer_ops_capture_and_commit`, `xfs_defer_ops_continue`, `xfs_defer_ops_capture_abort`, and `xfs_defer_resources_rele` support log recovery and delayed continuation.
- `xfs_defer_start_recovery`, `xfs_defer_cancel_recovery`, and `xfs_defer_finish_recovery` wrap recovered intent replay.
- The local barrier defer type forces separation between adjacent deferred work groups.

## Control Flow
Normal intake begins with `xfs_defer_add`, which appends work to the last compatible `xfs_defer_pending` or allocates a new pending group. Finishing starts in `xfs_defer_finish_noroll`: create intent items for all intake entries, isolate paused entries, splice active work to a pending list, roll the transaction if intents exist or a previous item was partly processed, relog old intents if needed, and finish the first pending group. The loop repeats until no active pending work remains.

`xfs_defer_finish_one` creates a done item for the current intent and calls the op's `finish_item` for each work item. If a callback returns `-EAGAIN`, the item is put back, a replacement intent is logged for the unfinished work, cleanup runs, and the outer finish loop rolls before trying again. Non-retry errors abort logged intents, force shutdown for in-core corruption protection, and cancel remaining work.

Transaction rolling goes through `xfs_defer_trans_roll`, which saves buffers and inodes marked to remain held, calls `xfs_trans_roll`, and rejoins resources to the new transaction. Recovery capture moves dfops and reservation state to `struct xfs_defer_capture`, commits the current transaction, and later `xfs_defer_ops_continue` locks/rejoins captured resources and restores the deferred list to a fresh transaction.

## Dependencies
- Includes transaction internals, buffer/inode log item types, icache, log and AIL helpers, tracepoints, rmap/refcount/bmap/allocation intent caches, DA format/btree, attr, and exchange-map intent support.
- Depends on each `struct xfs_defer_op_type` implementation to provide intent creation, done creation, item finish, cancellation, recovery, and optional relog callbacks.
- Uses transaction flags such as `XFS_TRANS_PERM_LOG_RES`, `XFS_TRANS_DIRTY`, `XFS_TRANS_HAS_INTENT_DONE`, and `XFS_TRANS_LOWMODE`.
- Uses list manipulation heavily for transaction dfops, pending lists, paused lists, recovery capture lists, and item work queues.

## Integration Points
- Central service for bmap, refcount, rmap, extent-free, attr, realtime, and exchange-map deferred operations.
- Coordinates with log recovery by converting recovered intent log items into pending work and by capturing newly generated follow-on work.
- Interacts with transaction reservation and rolling so multi-step metadata operations can obey lock ordering and reservation limits.
- Held-resource save/restore integrates with buffer and inode transaction items to keep selected locks/references across rolls.
- Cache init/destroy functions are part of XFS module/filesystem initialization and teardown.

## Risks
- Intent/done ordering is crash-consistency critical; logging a done item too early or failing to relog unfinished work can cause lost or repeated metadata updates.
- `-EAGAIN` continuations require callbacks to leave the work item in a resumable state and reserve enough space for the replacement intent.
- Resource capture limits are fixed by `XFS_DEFER_OPS_NR_INODES` and `XFS_DEFER_OPS_NR_BUFS`; exceeding them indicates corruption or an unsupported caller pattern.
- Paused work is intentionally requeued indefinitely, so callers must avoid data dependencies that require paused work to finish immediately.
- Error paths force shutdown after aborting intents, which is correct for corruption protection but makes false positives severe.

## Test/Build Signals
- Build coverage must include all deferred op types because cache initialization calls every intent-cache initializer.
- fstests involving reflink, rmap, refcount, bmap updates, extent freeing, parent pointers, xattrs, and exchange-range operations exercise chained deferred work.
- Crash-recovery tests should verify intent replay, done suppression, continuation after `-EAGAIN`, and capture/continue flows.
- Low-log-space or long-running metadata-update tests are important for intent relogging and log-tail movement.
