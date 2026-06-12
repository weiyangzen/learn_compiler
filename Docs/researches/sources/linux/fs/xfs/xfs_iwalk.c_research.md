# Research: sources/linux/fs/xfs/xfs_iwalk.c

## Purpose
This file implements generic XFS inode and inode-btree walking. It iterates allocated inodes or raw inobt records from a starting inode, supports AG-scoped and threaded walks, batches inobt records so callbacks can run without holding btree cursors, and performs inode cluster readahead.

## Important APIs and Data Structures
Public APIs are `xfs_iwalk`, `xfs_iwalk_threaded`, and `xfs_inobt_walk`. The central internal structure is `struct xfs_iwalk_ag`, which tracks mount, transaction, perag, start and last inode, cached `struct xfs_inobt_rec_incore` records, callback pointers, callback data, prefetch sizing, and flags such as `trim_start`, `skip_empty`, and `drop_trans`.

## Control Flow
Walk setup computes a prefetch record count, allocates a record cache, and iterates allocation groups from the start inode. `xfs_iwalk_ag_start` positions an inobt cursor at or before the start agino and trims the first record so earlier inodes look free. `xfs_iwalk_ag` reads inobt records in order, skips empty chunks when requested, starts inode-buffer readahead for allocated chunks, and fills the cache. When the cache is full or the AG ends, `xfs_iwalk_run_callbacks` drops the cursor and AGI buffer, optionally drops the empty transaction, invokes inode or inobt callbacks, and recreates the cursor after the last cached record. Threaded walking creates per-AG work items via `xfs_pwork`.

## Dependencies
The file depends on inode allocation btree APIs, allocation group references, XFS transactions, inode buffer readahead, per-work parallelism, health/corruption reporting, tracepoints, bit helpers, and btree cursor lifecycle management.

## Integration Points
`xfs_itable.c` uses `xfs_iwalk` for bulkstat and `xfs_inobt_walk` for inumbers. Other filesystem maintenance code can use the callback types declared in `xfs_iwalk.h`. Threaded mode integrates with `xfs_pwork` to process AGs concurrently while preserving per-AG traversal order.

## Risks
The walker must never call arbitrary callbacks while holding btree cursors or AGI buffers, because callbacks can iget, mutate, or otherwise recurse into filesystem code. Cursor restoration must advance monotonically or corruption is reported. Start trimming, same-AG termination, abort handling, transaction dropping, and perag reference transfer in threaded mode are all sensitive to off-by-one and lifetime errors.

## Test and Build Signals
Build signals include inode allocation btree, pwork, transaction, and buffer readahead dependencies. Runtime signals include bulkstat and inumbers correctness, resume from middle of inode chunks, AG-scoped walks, empty-chunk skipping, threaded walk abort handling, corruption detection for non-monotonic inobt records, and performance benefits from bounded readahead.
