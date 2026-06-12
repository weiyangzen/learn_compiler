# Research: sources/linux/fs/xfs/xfs_pwork.h

## Purpose
`xfs_pwork.h` declares a small parallel workqueue coordinator for XFS tasks that can split independent work items across CPUs while retaining a single error and completion accounting point.

## Important APIs/Data Structures
`xfs_pwork_work_fn` is the callback type invoked with an XFS mount and a queued `struct xfs_pwork`. `struct xfs_pwork_ctl` stores the workqueue, mount, callback, waitqueue, atomic outstanding count, and first error. `struct xfs_pwork` is embedded in caller-defined work items. `XFS_PWORK_SINGLE_THREADED` marks a sentinel pwork with no controller. Inline helpers `xfs_pwork_ctl_want_abort` and `xfs_pwork_want_abort` expose the shared error state.

## Control Flow
Callers initialize a controller with `xfs_pwork_init`, embed `struct xfs_pwork` in their own objects, queue them with `xfs_pwork_queue`, optionally poll with `xfs_pwork_poll`, and finally call `xfs_pwork_destroy` to tear down the workqueue and retrieve the first error.

## Dependencies
The header depends on Linux workqueue, waitqueue, and atomic types via included platform headers. The implementation in `xfs_pwork.c` uses XFS tracing, sysctl debug knobs, and the soft-lockup watchdog.

## Integration Points
Parallelized mount, scrub, repair, or scanning code can use this wrapper to avoid open-coding workqueue creation and shared error tracking. Workers should periodically call `xfs_pwork_want_abort` if continuing after another work item failed would waste work or risk inconsistent side effects.

## Risks
The controller records an error but does not prevent already queued work from running. Callers must design work functions to tolerate parallel execution and check abort state explicitly. `struct xfs_pwork` lifetime must exceed queued work completion.

## Test/Build Signals
Build signals are callback signature checking and availability of workqueue types. Runtime validation should confirm work item completion accounting reaches zero, `xfs_pwork_destroy` returns a worker error, polling wakes when all work finishes, and abort helpers become true after the first error.
