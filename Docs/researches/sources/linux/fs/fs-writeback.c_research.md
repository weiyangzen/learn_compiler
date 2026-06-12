# Research: sources/linux/fs/fs-writeback.c

## Purpose
This file implements dirty inode and page-cache writeback scheduling. It manages writeback work items, flusher worker execution, dirty inode lists, lazytime expiration, cgroup writeback ownership, superblock sync entry points, and immediate inode writeout.

## Important APIs/Data Structures
Key structures are `struct wb_writeback_work`, `struct writeback_control`, `struct bdi_writeback`, `struct backing_dev_info`, and the inode lists `b_dirty`, `b_io`, `b_more_io`, `b_dirty_time`, and `s_inodes_wb`. Important APIs include `__mark_inode_dirty()`, `wb_workfn()`, `wakeup_flusher_threads()`, `writeback_inodes_sb_nr()`, `writeback_inodes_sb()`, `try_to_writeback_inodes_sb()`, `sync_inodes_sb()`, `write_inode_now()`, `sync_inode_metadata()`, `wbc_attach_fdatawrite_inode()`, `wbc_detach_inode()`, and `wbc_account_cgroup_owner()`.

## Control Flow
Dirtying flows through `__mark_inode_dirty()`: filesystem dirty callbacks run when inode metadata becomes dirty, the inode is associated with a writeback context, dirty state is set, and a clean inode enters `b_dirty` or `b_dirty_time`. First dirty IO wakes the flusher lazily.

Worker flow starts in `wb_workfn()`, drains explicit work with `wb_do_writeback()`, then checks start-all, periodic old-data flush, and background-threshold flush. `queue_io()` moves expired dirty inodes to `b_io`; `writeback_sb_inodes()` pins a superblock, sets `I_SYNC`, attaches cgroup writeback context, calls `__writeback_single_inode()`, detaches ownership accounting, and requeues or removes the inode according to remaining dirty state.

Direct sync flow uses `bdi_split_work_to_wbs()` to issue work across cgroup writeback instances, waits on `wb_completion`, and then `wait_sb_inodes()` waits for already-started writeback tagged in the superblock.

## Dependencies
Dependencies include backing-device writeback state, page-cache tags, inode state bits, block plugging, sysctls, cgroup/memcg writeback, RCU, workqueues, tracepoints, superblock locking, and filesystem `write_inode` and `dirty_inode` operations.

## Integration Points
The file is a central bridge among memory dirty throttling, flusher workqueues, filesystems, cgroup writeback, sync/fsync paths, lazytime inode operations, and block-device writeback accounting.

## Risks
Risks include dirty inode livelock, losing dirty bits during concurrent writeback and redirty, cgroup ownership oscillation, sync missing inodes during wb switches, use-after-free around inodes being evicted, and excessive worker pressure. The code uses `I_SYNC`, `I_SYNC_QUEUED`, list locks, memory barriers paired with dirtying, RCU switch synchronization, bandwidth splitting, and time-bounded worker loops.

## Test/Build Signals
Build signals include tracepoint creation, cgroup writeback conditional branches, and sysctl registration for `vm.dirtytime_expire_seconds`. Runtime signals include dirtytime delayed work, flusher wakeups, exported writeback entry points, hung-task progress messages while waiting for completion, and behavior differences with `CONFIG_CGROUP_WRITEBACK`.
