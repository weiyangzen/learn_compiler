# Research: sources/linux/fs/xfs/xfs_buf_item_recover.c

## Purpose
Replays logged XFS buffer items during mount-time log recovery, including cancellation records, inode-buffer special replay, quota-buffer filtering, superblock growth updates, LSN-based replay suppression, and delayed writeback of recovered buffers.

## Important APIs/Data Structures
`struct xfs_buf_cancel` records cancelled buffer `(blkno,len)` pairs in `log->l_buf_cancel_table`. `xlog_buf_item_ops` registers recovery callbacks for `XFS_LI_BUF`. Public helpers allocate/free/check the cancel table. Major internal routines include `xlog_recover_buf_commit_pass1`, `xlog_recover_buf_commit_pass2`, `xlog_recover_validate_buf_type`, `xlog_recover_do_reg_buffer`, `xlog_recover_do_inode_buffer`, and `xlog_recover_get_buf_lsn`.

## Control Flow
Pass 1 validates the format iovec and records cancel items. Reordering sends normal buffers first, inode buffers later, and cancellation buffers last. Pass 2 skips cancelled buffers, reads the target buffer, compares on-disk metadata LSN to the replay LSN when possible, and then applies either regular region copies, inode `di_next_unlinked` updates, dquot-buffer replay, or primary superblock recovery. Recovered buffers are queued for delayed writeback, with special stale handling for inode buffers whose size differs from the current cluster size.

## Dependencies
Depends on log recovery infrastructure, buffer cache, dquot verification, directory/inode/AG/realtime buffer ops, superblock growth helpers, allocator perag setup, and XFS error reporting.

## Integration Points
Consumes buffer log vectors emitted by `xfs_buf_item.c`. Coordinates with quotaoff recovery through `log->l_quotaoffs_flag`, with superblock recovery through in-core mount updates, and with delayed writeback via the recovery buffer list.

## Risks
Incorrect cancellation refcounting can replay freed metadata over user data. LSN/UUID checks must avoid overwriting newer metadata while still replaying stale or unrecognized blocks. Inode-buffer replay intentionally updates only unlinked-list fields, so widening the copied range would conflict with inode item recovery.

## Test/Build Signals
Build signals include availability of all buffer verifier ops under feature configs. Runtime signals include clean log recovery, cancelled buffer traces, mount failure on corrupt log items, correct growfs recovery, and verifier/CRC behavior after replay.
