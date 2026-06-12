# Research: sources/linux/drivers/edac/wq.c

## Purpose
`wq.c` provides a tiny ordered workqueue wrapper for the EDAC subsystem. It centralizes creation and teardown of the global EDAC poller queue and exposes helper functions used by other EDAC code to queue, modify, and synchronously stop delayed work items without each driver managing its own workqueue.

## Important APIs/Data Structures
- The only state is the static `struct workqueue_struct *wq`.
- `edac_queue_work()` wraps `queue_delayed_work(wq, ...)`.
- `edac_mod_work()` wraps `mod_delayed_work(wq, ...)`.
- `edac_stop_work()` calls `cancel_delayed_work_sync()` and then `flush_workqueue(wq)` to guarantee no queued callback remains in flight.
- `edac_workqueue_setup()` allocates the shared ordered workqueue with `alloc_ordered_workqueue("edac-poller", WQ_MEM_RECLAIM)`.
- `edac_workqueue_teardown()` destroys the queue and nulls the global pointer.

## Control Flow
- Subsystem init elsewhere is expected to call `edac_workqueue_setup()` once before any polling work is scheduled.
- Drivers that use delayed polling submit tasks through `edac_queue_work()` and reschedule through `edac_mod_work()`.
- During driver or subsystem teardown, `edac_stop_work()` provides the synchronous cancellation path for individual delayed works.
- Final subsystem shutdown calls `edac_workqueue_teardown()` to destroy the shared queue.

## Dependencies
- Depends on the generic Linux workqueue API and declarations from `edac_module.h`.
- The file assumes a higher-level EDAC init/exit path serializes setup and teardown around all users of the global queue.

## Integration Points
- Exported functions are shared subsystem utilities rather than a standalone driver interface.
- The ordered queue name `"edac-poller"` indicates it is intended for EDAC polling tasks that should execute serially and be reclaim-safe.
- `WQ_MEM_RECLAIM` makes the queue usable in low-memory contexts where EDAC polling still needs forward progress.

## Risks
- There is no local null guard in `edac_queue_work()`, `edac_mod_work()`, or `edac_stop_work()`, so callers must ensure setup has completed and teardown has not started.
- Because the queue is ordered and global, a slow polling callback can delay unrelated EDAC pollers.
- `flush_workqueue()` in `edac_stop_work()` is conservative and can synchronize unrelated EDAC work items, which is safe but can amplify teardown latency.

## Test/Build Signals
- The file is simple enough that build/link success of its exported symbols is the main static signal.
- Runtime validation is straightforward: queueing, rescheduling, and stopping a delayed work item should all operate on the shared `"edac-poller"` queue.
- Allocation failure is surfaced as `-ENODEV` from `edac_workqueue_setup()`, giving the subsystem a clean early-failure path.
