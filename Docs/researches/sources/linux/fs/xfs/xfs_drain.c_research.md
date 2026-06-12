# Research: sources/linux/fs/xfs/xfs_drain.c

## Purpose
Implements passive draining of deferred intent activity for allocation groups and realtime groups, primarily so online scrub/repair can wait for in-flight intent chains to finish before checking group metadata.

## Important APIs/Data Structures
Uses `struct xfs_defer_drain` counters and waitqueues from `xfs_drain.h`. `xfs_defer_drain_waiter_gate` is a static key that avoids waitqueue checks when no drain waiters are active. Public functions include waiter enable/disable, drain init/free, `xfs_group_intent_get`, `xfs_group_intent_put`, `xfs_group_intent_drain`, and `xfs_group_intent_busy`.

## Control Flow
Initialization zeroes the intent counter and initializes waiters. Intent get obtains a passive group reference by fsblock and type, traces it, and increments the drain counter. Intent put traces, decrements the counter, wakes waiters if the count reaches zero and the static key indicates waiters exist, then drops the group reference. Drain waits killably until the counter is zero. Busy returns whether any intents remain.

## Dependencies
Depends on XFS group lookup/refcounting, atomic operations, waitqueues, static branches, memory barriers, and tracepoints.

## Integration Points
Deferred work creators use intent get/put around metadata updates. Scrub/repair can call drain after taking suitable locks to avoid false corruption reports from partially completed intent chains.

## Risks
Every created deferred work item must increment early and decrement exactly once when finished or cancelled; leaks cause permanent drain waits, while missed increments allow scrub races. Static key updates cannot be called while holding locks that memory reclaim or writeback might need.

## Test/Build Signals
Requires `CONFIG_XFS_DRAIN_INTENTS` for this implementation. Runtime signals include no stuck drain waits, correct wakeups when intent counts reach zero, and tracepoints for hold/release/wait.
