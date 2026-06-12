# Research: sources/linux/fs/xfs/xfs_pwork.c

## Purpose
`xfs_pwork.c` implements the parallel workqueue abstraction declared in `xfs_pwork.h`. It lets callers queue many independent work items, track outstanding work, record the first error, and poll completion while touching the soft-lockup watchdog.

## Important APIs/Data Structures
The key exported functions are `xfs_pwork_init`, `xfs_pwork_queue`, `xfs_pwork_destroy`, and `xfs_pwork_poll`. The internal worker `xfs_pwork_work` retrieves the embedding `struct xfs_pwork`, calls `pctl->work_fn`, stores the first nonzero error in `pctl->error`, decrements `pctl->nr_work`, and wakes `poll_wait` on the final item.

## Control Flow
Initialization optionally reads `xfs_globals.pwork_threads` under debug builds, traces the requested parallelism, allocates an unbound, sysfs-visible, freezable workqueue named from the caller tag and PID, and initializes accounting. Queueing initializes each work item and increments the outstanding count before submitting it. Destruction calls `destroy_workqueue`, which drains queued work, clears the pointer, and returns the recorded error. Polling waits in one-second intervals until outstanding work reaches zero and touches the soft-lockup watchdog between waits.

## Dependencies
The implementation depends on Linux workqueues, waitqueues, atomics, `touch_softlockup_watchdog`, and XFS trace/sysctl/debug globals. It uses the mount pointer only to pass to callbacks and emit trace events.

## Integration Points
Any XFS subsystem doing parallel scans or cleanup can use this wrapper instead of direct workqueue management. The header's abort helpers integrate with the shared `error` field so workers can stop early when another worker failed.

## Risks
`pctl->error` is not protected by a lock or atomic compare/exchange; the design records a best-effort first error and assumes racing writes of nonzero errors are acceptable. Work continues after errors unless callbacks check abort state. Queue users must keep both controller and embedded work items alive until `xfs_pwork_destroy`.

## Test/Build Signals
Build signals include tracepoint and workqueue API compatibility. Runtime validation should observe all queued callbacks running, `poll` waking when `nr_work` reaches zero, error propagation through destroy, and no soft-lockup warnings during long polling callers.
