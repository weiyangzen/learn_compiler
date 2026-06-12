# Research: sources/linux/fs/xfs/xfs_trans_dquot.c

## Purpose
This file implements quota accounting within XFS transactions. It records per-transaction dquot reservations and usage deltas, reserves quota against user/group/project dquots, applies committed deltas to in-core dquots, logs dirty dquots, and unwinds reservations when transactions abort.

## Important APIs/data structures
Important APIs include `xfs_trans_dqjoin`, `xfs_trans_log_dquot`, `xfs_trans_dup_dqinfo`, `xfs_trans_mod_dquot_byino`, `xfs_trans_mod_dquot`, `xfs_trans_apply_dquot_deltas`, `xfs_trans_unreserve_and_mod_dquots`, `xfs_trans_reserve_quota_bydquots`, `xfs_trans_reserve_quota_nblks`, `xfs_trans_reserve_quota_icreate`, `xfs_trans_free_dqinfo`, and `xfs_quota_reserve_blkres`. Data structures include `struct xfs_dquot`, `struct xfs_dqtrx`, transaction `t_dqinfo`, and dquot resource counters for blocks, realtime blocks, and inodes.

## Control flow
Reservation calls check quota enforcement and warning thresholds, then increment dquot reserved counters and mirror the reservation into transaction dqtrx slots. Mutation calls accumulate deltas by field. On commit, dquots are locked and joined to the transaction, counters and reservation fields are adjusted, limits/timers are updated, dquots are marked dirty, and dquot log items are dirtied. On abort, only reservations are released, leaving usage deltas unapplied.

## Dependencies
The file depends on XFS quota state, dquot locking, transaction item handling, quota warning ABI values, default quota limits, health reporting, tracepoints, and optional `CONFIG_XFS_LIVE_HOOKS`.

## Integration points
Inode block and inode allocation paths call the reservation helpers. Transaction commit and cancel paths call the apply/unreserve functions. Online fsck can attach live hooks to observe quota delta scheduling and application.

## Risks
All-or-nothing reservation unwind must be correct across user, group, and project dquots. Reservation math is subtle when allocations exceed transaction reservations or when delayed allocation reservations were made outside a transaction. Incorrect locking order can deadlock multiple dquots.

## Test/build signals
Test quota hard/soft limits, warning delivery, project quota `ENOSPC` behavior, realtime quota paths, delayed allocation conversion, transaction aborts, bigtime dquot upgrades, and live-hook builds. Debug assertions should cover reserved counters staying at least as large as used counters.
