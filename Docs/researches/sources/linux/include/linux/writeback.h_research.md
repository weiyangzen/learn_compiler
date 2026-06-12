# Research: sources/linux/include/linux/writeback.h

## Purpose
This header declares filesystem and memory-management writeback control structures and APIs. It coordinates dirty page writeback, backing-device domains, cgroup writeback ownership, dirty throttling, folio writeback iteration, and writeback-related inode/superblock operations.

## Important APIs/data structures
- `enum writeback_sync_modes` selects asynchronous `WB_SYNC_NONE` or full synchronous `WB_SYNC_ALL` behavior.
- `struct writeback_control` is the stack-local control block passed to writeback code, with write limits, skipped-page count, byte range, sync flags, writeback flags, folio batch state, index/error state, and optional cgroup writeback ownership fields.
- `wbc_to_write_flags()` maps writeback mode to block operation flags such as `REQ_SYNC` or `REQ_BACKGROUND`.
- `wbc_to_tag()` selects `PAGECACHE_TAG_TOWRITE` or `PAGECACHE_TAG_DIRTY`.
- `struct wb_domain` tracks proportional writeback completions and dirty-limit state for a global or cgroup domain.
- `struct dirty_throttle_control` carries dirtyable memory, dirty counts, thresholds, per-writeback counterparts, position ratio, and exceeded/freerun state.
- APIs include superblock/inode writeback triggers, flusher wakeups, inode writeback wait/list removal, cgroup writeback attach/detach/accounting, dirty limit calculations, bandwidth update, balance dirty pages, writeback iteration, writepages, tagging, dirty folio helpers, and inode writeback marking.

## Control flow
Dirtying paths call throttling helpers when limits are approached. Flusher paths build a `writeback_control`, tag or iterate dirty folios, call filesystem `writepages`, and account/write flags based on sync mode and background/kupdate context. Cgroup writeback attaches inodes to writeback domains and can associate bios with the relevant blkcg. Completion feedback updates writeback bandwidth and domain proportions.

## Dependencies
The header depends on scheduler, workqueue, filesystem, flexible proportions, backing device definitions, block operation flags, and folio batches. Cgroup writeback paths include cgroup and bio support.

## Integration points
Filesystems, page cache, backing device infrastructure, block layer, memcg/cgroup writeback, flusher threads, sysctl dirty settings, and inode lifecycle code all integrate through this API.

## Risks
`writeback_control` fields are stack-local and must be initialized so unspecified fields are zero. Cgroup writeback ownership can be confused if async layers keep accounting after the initial phase; `no_cgroup_owner` exists to prevent that. Dirty limits use time-smoothed state to avoid livelock, so incorrect domain reset or threshold calculations can over-throttle or under-throttle writers. Page-cache tag selection affects livelock avoidance.

## Test/build signals
Build with and without `CONFIG_CGROUP_WRITEBACK`. Runtime signals include sync and background writeback, dirty throttling under sustained writes, cgroup-specific writeback and blkcg bio association, flusher wakeups, inode detach on free, writeback iterator progress, and dirty sysctl threshold behavior.
