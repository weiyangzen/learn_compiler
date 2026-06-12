# Research: sources/linux/fs/xfs/xfs_log_recover.c

## Purpose
`xfs_log_recover.c` implements XFS journal discovery and recovery. It locates the circular log head and tail, validates and trims torn or stale records, replays logged transactions in two passes, tracks and finishes deferred intent work, recovers unlinked inode lists, refreshes superblock state after replay, and cancels pending recovery work on mount failure.

## Important APIs/Data Structures
Top-level exported APIs are `xlog_recover`, `xlog_recover_finish`, `xlog_recover_cancel`, `xlog_recover_release_intent`, `xlog_recover_iget`, `xlog_recover_iget_handle`, `xlog_buf_readahead`, `xlog_recover_intent_item`, and `xlog_recover_finish_intent`. Key internal data structures are `struct xlog`, `struct xlog_rec_header`, `struct xlog_op_header`, `struct xlog_recover`, `struct xlog_recover_item`, the recovery transaction hash table, delayed-write buffer lists, and `log->r_dfops` for recovered intents. The `xlog_recover_item_ops` table dispatches item-specific pass/reorder/readahead/replay functions for buffers, inodes, dquots, quotaoff, icreate, extent-free, rmap, refcount, bmap, attr, exchange-range, and realtime intent/done items.

## Control Flow
Recovery starts with `xlog_recover`, which finds head/tail via `xlog_find_tail`, verifies the superblock LSN, rejects recovery on read-only devices or unknown log-incompat features, optionally delays for debug, and calls `xlog_do_recover` if the log is dirty. Head/tail discovery reads cycle numbers, finds zeroed regions, searches backward and forward for record headers, checks clean unmount records, runs CRC passes to trim torn writes, verifies tail overwrite cases, sets in-core log state, and clears stale blocks beyond the head. `xlog_do_log_recovery` allocates the cancelled-buffer table, performs pass 1 to collect cancellations, and pass 2 to replay. Each pass reads log record headers/data from tail to head, handling physical log wrap, validates headers, CRC-checks and unpacks cycle data, parses operation headers into transaction containers, reorders items, runs item-specific recovery callbacks, and drains delayed-write buffers at LSN boundaries. `xlog_recover_finish` later runs recovered intents under `GFP_NOFS`, forces the log, processes AGI unlinked inode buckets, and frees leftover CoW staging extents.

## Dependencies
This file depends on XFS log private structures, transaction and defer subsystems, inode cache, quota attach, buffer item recovery, allocation/inode AG metadata, reflink cleanup, tracepoints, corruption/error reporting, and mount/device helpers. It uses low-level block-device I/O through `xfs_rw_bdev`, kernel memory allocation, lists, hlist hash tables, delayed-write buffers, and endian conversion.

## Integration Points
`xfs_mount.c` drives recovery through log mount and finish sequencing: first replay buffers/inodes and collect intents before root/RT inodes are available, then finish intents and iunlink cleanup after mount has enough metadata state. Item-specific recovery modules plug into `xlog_recover_item_ops`. Buffer recovery interacts with the cancelled-buffer table and delwri lists. Intent recovery hands pending work to the defer subsystem and AIL.

## Risks
The file handles corrupted, stale, partially written, wrapped, or foreign-format logs, so boundary and validation mistakes can either reject recoverable filesystems or replay unsafe data. CRC mismatch policy differs between CRC-enabled and older filesystems. Recovery item ordering is critical for inode allocation buffers, inode items, unlink buffers, and cancelled buffers. Errors during replay force log shutdown to prevent partial checkpoint writeback. Intent replay can create more deferred work and must preserve ordering through capture lists.

## Test/Build Signals
Build signals include complete item-ops table coverage for every supported log item type and compile coverage for CRC/logv2/realtime intent paths. Runtime signals should include clean log detection, dirty log replay, torn-write truncation warnings, stale-block clearing, duplicate/unknown log feature rejection, two-pass cancellation behavior, recovery of unlinked inodes, intent replay ordering, CoW staging cleanup, and correct cancellation when mount recovery fails.
