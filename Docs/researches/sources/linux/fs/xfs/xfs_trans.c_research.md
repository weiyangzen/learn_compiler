# Research: sources/linux/fs/xfs/xfs_trans.c

## Purpose
`xfs_trans.c` implements the core XFS transaction handle lifecycle: initialize transaction reservations, allocate and reserve transaction resources, track superblock deltas, manage transaction log items, run precommit callbacks, commit or cancel transactions, roll permanent transactions, and provide higher-level allocation helpers for inode, inode creation, inode ownership changes, and directory updates.

## Important APIs/Data Structures
- `xfs_trans_cache` is the kmem cache backing `struct xfs_trans` allocations.
- `xfs_trans_init` precomputes mount transaction reservations with `xfs_trans_resv_calc` and optionally traces each reservation.
- `xfs_trans_alloc` allocates a transaction handle, starts write accounting unless suppressed, reserves filesystem blocks, realtime extents, and log space, and retries once after blockgc if regular space reservation returns `-ENOSPC`.
- `xfs_trans_alloc_empty` creates a zero-reservation transaction for safe metadata queries that need transaction-style buffer recursion handling.
- `xfs_trans_mod_sb`, `xfs_trans_apply_sb_deltas`, and `xfs_trans_unreserve_and_mod_sb` accumulate, log, and apply superblock counter and geometry changes.
- `xfs_trans_add_item`, `xfs_trans_del_item`, and `xfs_trans_free_items` manage the transaction's `t_items` list of `struct xfs_log_item` objects.
- `xfs_trans_commit`, `__xfs_trans_commit`, `xfs_trans_cancel`, and `xfs_trans_roll` are the main completion and continuation APIs.
- Higher-level helpers `xfs_trans_alloc_inode`, `xfs_trans_reserve_more`, `xfs_trans_reserve_more_inode`, `xfs_trans_alloc_icreate`, `xfs_trans_alloc_ichange`, and `xfs_trans_alloc_dir` combine transaction allocation with inode locking and quota reservation patterns.

## Control Flow
Initialization starts with `xfs_trans_init`, which fills the mount's transaction reservation table and emits reservation tracepoints when tracepoints are enabled.

Basic allocation flows through `xfs_trans_alloc`: allocate a zeroed transaction via `__xfs_trans_alloc`, enter the transaction NOFS allocation context, optionally take the superblock internal write reference, and call `xfs_trans_reserve`. Reservation decrements free data blocks, reserves log ticket space, and then decrements free realtime extents. If later reservation steps fail, it unwinds earlier block or log reservations. A data-block `-ENOSPC` triggers one non-synchronous blockgc flush and retry.

Commit begins in `xfs_trans_commit`. Permanent log-reservation transactions first finish deferred operations with `xfs_defer_finish_noroll`; errors cancel the transaction. `__xfs_trans_commit` then applies superblock and dquot deltas, sorts log items for precommit lock ordering, runs dirty item `iop_precommit` callbacks, and exits early through unreserve/free handling if the transaction is not dirty. Dirty transactions check for log shutdown, submit to the CIL with `xlog_cil_commit`, free the transaction, and force the log if `XFS_TRANS_SYNC` is set.

Cancellation marks dirty transactions as corruption-triggering errors unless the filesystem is already shutting down. It rejects cancellation with pending deferred ops by forcing dirty handling, unreserves superblock and dquot state, ungrants any log ticket, releases or aborts attached log items, and frees the transaction.

Rolling duplicates permanent transaction state with `xfs_trans_dup`, commits the old transaction with ticket regrant requested, restores the NOFS context on the duplicate, regrants log space, and preserves the original log reservation/count. The duplicate inherits remaining block and realtime reservations plus deferred ops, while the old transaction is restricted to already-used reservation accounting.

The inode and directory helper flows layer locking and quota reservations on top of basic allocation. They attach dquots, reserve quota, retry after quota/blockgc reclamation for `-EDQUOT` or `-ENOSPC`, and return joined inodes that will be unlocked by transaction completion unless the helper documents manual unlock responsibility.

## Dependencies
- Includes XFS mount, log, transaction reservation, transaction private, quota, dquot item, inode, icache, deferred operation, realtime bitmap/group, superblock, error, extent-busy, and trace headers.
- Uses log ticket APIs (`xfs_log_reserve`, `xfs_log_regrant`, ticket ungrant/regrant helpers), CIL commit (`xlog_cil_commit`), and log force/shutdown checks.
- Uses block and realtime free-space counters (`xfs_dec_fdblocks`, `xfs_add_fdblocks`, `xfs_dec_frextents`, `xfs_add_frextents`) and lazy superblock feature checks.
- Uses dquot reservation and delta helpers for quota accounting and cleanup.
- Uses inode locking and join helpers (`xfs_ilock`, `xfs_iunlock`, `xfs_trans_ijoin`, `xfs_lock_two_inodes`) in high-level allocation helpers.
- Uses tracepoints from `xfs_trace.h` for reservation calculation, transaction allocation, duplication, commit, cancel, roll, add-item, free-items, free, and abort visibility.

## Integration Points
- Exports the transaction lifecycle consumed by XFS metadata update paths through declarations in `xfs_trans.h`.
- Feeds the CIL/log subsystem with dirty transaction items and reservation tickets.
- Integrates with deferred operations by moving dfops across duplicates and finishing permanent transaction deferred work before final commit.
- Integrates with quota by reserving blocks/inodes against dquots and applying/unreserving dquot deltas at commit or cancel.
- Integrates with superblock accounting by collecting deltas during metadata operations and applying them to per-cpu counters, incore superblock fields, and on-disk superblock buffers as feature flags require.
- Integrates with buffer and inode log item implementations through each item's `struct xfs_item_ops` callbacks for sorting, precommit, and release.

## Risks
- Reservation unwind ordering is critical. A failed realtime extent reservation must release the log ticket and previously reserved data blocks; a missed unwind would leak global space or log grant.
- `xfs_trans_mod_sb` enforces reserved-block accounting. Allocating more blocks than reserved forces shutdown to avoid inconsistent metadata accounting.
- Precommit callbacks run after the transaction is already dirty; errors force shutdown because there is no safe in-memory rollback path.
- Dirty transaction cancellation intentionally shuts down the filesystem when no shutdown is already in progress. Callers must not cancel dirty transactions as normal control flow.
- Rolling permanent transactions transfers remaining reservations and writer accounting. Incorrect use can leave locks, deferred operations, or quota state attached to the wrong transaction.
- Helper retry paths drop and reacquire inode locks around quota or blockgc reclamation. Callers must tolerate dquot/inode state changing across retries.

## Test/Build Signals
- Build coverage must compile transaction allocation, CIL/log ticket calls, quota support paths, realtime extent accounting, and tracepoint references.
- Transaction smoke tests should cover clean commit, dirty commit, sync commit, empty transaction commit, cancel of clean transactions, and dirty-cancel shutdown behavior.
- ENOSPC tests should exercise block reservation retry, reservationless directory update fallback, and `xfs_trans_reserve_more` unwind behavior.
- Quota tests should cover inode allocation, ownership changes, directory updates, forced quota reservations, and retry after `-EDQUOT`.
- Realtime and rtgroup tests should cover `t_rtx_res`, `t_frextents_delta`, and superblock frextents handling.
- Log-stress tests should exercise permanent transaction rolling, deferred operation completion, ticket regrant, and synchronous log forcing.
