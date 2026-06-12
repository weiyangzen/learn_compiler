# Research: sources/linux/samples/workqueue/stall_detector/wq_stall.c

## Purpose
`wq_stall.c` is a deliberately disruptive test module for validating workqueue stall detector diagnostics.

## Important APIs/data structures
It declares a wait queue, an atomic wake condition, and two `struct work_struct` instances. It uses `INIT_WORK`, `schedule_work`, `wait_event_idle`, `flush_work`, and the current task's `PF_WQ_WORKER` flag.

## Control flow
Module init schedules `stall_work1`. The first work item queues `stall_work2` on the same pool, clears `PF_WQ_WORKER`, and waits until module unload. Because the workqueue concurrency manager no longer sees the worker as sleeping, the second item remains stuck until the watchdog reports a lockup. Module exit sets the wake condition, wakes the wait queue, flushes both works, and unloads cleanly.

## Dependencies
It depends on kernel workqueue internals, scheduler task flags, wait queues, atomics, and module infrastructure.

## Integration points
It tests the kernel workqueue watchdog and diagnostic path rather than providing a production feature.

## Risks
Loading the module intentionally triggers a stall warning after roughly 30-60 seconds. It mutates `current->flags`, so cleanup must restore `PF_WQ_WORKER` before workqueue cleanup.

## Test/build signals
Build as `wq_stall.ko`. Runtime success is the expected `BUG: workqueue lockup` diagnostic followed by clean unload messages after module removal.
