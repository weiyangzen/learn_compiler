# Research: sources/linux/fs/xfs/xfs_inode_item_recover.c

## Purpose
This file implements log recovery for XFS inode log items. It replays logged inode cores and fork contents into on-disk inode buffers, handles old 32-bit log format conversion, performs readahead for inode buffers, and repairs fork btree ownership after extent swap recovery.

## Important APIs and Data Structures
The exported integration object is `xlog_inode_item_ops`, with `ra_pass2` and `commit_pass2` callbacks. Important helpers include `xlog_recover_inode_ra_pass2`, `xlog_recover_inode_commit_pass2`, `xfs_log_dinode_to_disk`, `xlog_dinode_verify_extent_counts`, `xlog_recover_inode_dbroot`, and `xfs_recover_inode_owner_change`. The main data structures are `struct xlog_recover_item`, `struct xfs_inode_log_format`, `struct xfs_log_dinode`, `struct xfs_dinode`, `struct xfs_buf`, and the delayed write `buffer_list`.

## Control Flow
Recovery starts by reading or converting the inode log format record, skipping replay if the inode buffer was cancelled. It reads the target inode buffer, validates inode magic and log dinode shape, and uses inode LSN or legacy flush iteration ordering to skip stale log records. It validates fork formats, extent counts, fork offsets, and log dinode size before converting the logged core to disk-endian form. It then copies or converts data fork and attribute fork payloads, optionally replays owner changes for extent-swap recovery, recalculates the inode CRC, verifies the result, marks the buffer as log recovery output, and queues it for delayed writeback.

## Dependencies
The code depends on XFS log recovery, inode format conversion, buffer IO, inode verification, bmap btree conversion, realtime metadata btrees, CRC calculation, delayed write queues, tracepoints, and corruption reporting helpers. Owner-change recovery depends on temporary `xfs_inode` construction and btree owner rewrite helpers rather than normal cache-coherent inode lookup.

## Integration Points
`xlog_inode_item_ops` is consumed by the log recovery dispatcher for `XFS_LI_INODE` items. The replayed buffers flow into the recovery delayed-write list. The owner-change path integrates with extent-swap logging by changing data or attr fork btree block owners after the inode core is replayed.

## Risks
Recovery runs without normal transactions, so the owner-change path must instantiate and tear down an inode manually without triggering inactive processing. Incorrect LSN comparison, flush-iteration handling, fork format validation, or extent counter conversion can replay stale or corrupt metadata. Bigtime and large-extent-count feature flags must match the mounted filesystem, and invalid recovered dinodes must be caught before writeback.

## Test and Build Signals
Build signals include successful compilation with inode log recovery, bmap btree, realtime rmap/refcount, and log recovery dependencies. Runtime signals include clean mount after crash recovery, skipped replay for cancelled or newer inodes, detection of corrupt log dinodes, successful recovery of data and attr fork payloads, and correct recovery after extent swap operations on CRC-enabled filesystems.
