# Research: sources/linux/include/linux/backing-dev-defs.h

## Purpose
This header provides the core data definitions for Linux backing devices and writeback domains. It separates structural state from helper APIs so filesystem, memory-management, and block writeback code can share a common representation.

## Important APIs/Data Structures
Important definitions are `struct backing_dev_info`, `struct bdi_writeback`, `struct wb_completion`, `struct wb_lock_cookie`, `enum wb_state`, `enum wb_stat_item`, and `enum wb_reason`. `bdi_writeback` holds dirty inode lists, bandwidth estimates, rate limits, work queues, counters, and optional cgroup writeback state. `backing_dev_info` owns the root writeback instance, device identity, ratios, capabilities, wait queue, and optional debug/cgroup indexes.

## Control Flow
The file itself contains mostly state and inline reference helpers. With `CONFIG_CGROUP_WRITEBACK`, non-root writeback instances use `percpu_ref` reference counting, while the embedded root `bdi->wb` is treated as always pinned. Without cgroup writeback, helpers become no-ops.

## Dependencies
It depends on list/radix/rbtree primitives, spinlocks, percpu counters and refs, flexible proportions, timers, workqueues, krefs, and wait queues.

## Integration Points
This is consumed by `backing-dev.h`, writeback workers, inode dirty accounting, cgroup writeback, block throttling, debugfs, and filesystem sync paths.

## Risks
Risks center on incorrect locking around dirty lists, stale cgroup writeback refs, wrong root-vs-cgroup lifetime assumptions, and counter accuracy limits.

## Test/Build Signals
Configuration coverage should include builds with and without `CONFIG_CGROUP_WRITEBACK` and `CONFIG_DEBUG_FS`. Runtime signals include stable dirty-page accounting, no writeback refcount warnings, and correct completion wait behavior.
