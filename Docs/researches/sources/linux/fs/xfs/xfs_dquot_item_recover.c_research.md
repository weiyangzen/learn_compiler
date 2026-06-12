# Research: sources/linux/fs/xfs/xfs_dquot_item_recover.c

## Purpose
Recovers logged dquot and quotaoff items during XFS log replay.

## Important APIs/Data Structures
Registers `xlog_dquot_item_ops` for `XFS_LI_DQUOT` and `xlog_quotaoff_item_ops` for `XFS_LI_QUOTAOFF`. Dquot recovery consumes `struct xfs_dq_logformat` plus a logged `struct xfs_disk_dquot`. Quotaoff recovery updates `log->l_quotaoffs_flag` with disabled quota types.

## Control Flow
Readahead skips if quotas are not mounted, the dquot payload is missing/short, or the quota type was turned off; otherwise it prefetches the dquot buffer. Commit pass 2 validates mount quota flags, payload size, quotaoff filtering, dquot contents, and target format. It reads the on-disk dquot buffer, skips replay if the disk LSN is newer, copies the logged dquot into the buffer, updates CRC if needed, verifies the recovered block, marks the buffer as log recovery, and queues delayed writeback. Quotaoff pass 1 records which quota types should suppress later dquot replay.

## Dependencies
Depends on log recovery, dquot and dqblk verifiers, buffer read/delwri APIs, quota mount flags, and error reporting.

## Integration Points
Pairs with dquot log items emitted by `xfs_dquot_item.c` and quotaoff records emitted by quota management. Its `l_quotaoffs_flag` also influences dquot-buffer replay in buffer recovery.

## Risks
Recovery cannot rely solely on current superblock quota bits because superblock replay may not have completed. Missing quotaoff filtering can resurrect disabled quota records. LSN comparison and CRC update must preserve newer on-disk dquots.

## Test/Build Signals
Signals include successful mount recovery with dirty quotas, ignored dquots after quotaoff, verifier failures for corrupt log payloads, and delayed writeback of recovered dquot buffers.
