# Research: sources/linux/io_uring/io-wq.c

## Purpose
`io-wq.c` implements io_uring's worker thread pool for blocking or deferred work. It manages bounded/unbounded worker accounting, hashed serialization, worker creation and exit, cancellation, CPU affinity, and hotplug handling.

## Important APIs/Data Structures
Core structures are `struct io_worker`, `struct io_wq_acct`, and `struct io_wq`. Public APIs include `io_wq_create()`, `io_wq_enqueue()`, `io_wq_hash_work()`, `io_wq_cancel_cb()`, `io_wq_exit_start()`, `io_wq_put_and_exit()`, `io_wq_set_exit_on_idle()`, `io_wq_cpu_affinity()`, `io_wq_max_workers()`, `io_wq_worker_running()`, `io_wq_worker_sleeping()`, and `io_wq_worker_stopped()`.

## Control Flow
`io_wq_create()` initializes per-account queues and CPU masks. `io_wq_enqueue()` inserts work, respecting exit/cancel flags, wakes an idle worker or creates one. Workers loop in `io_wq_worker()`, pull eligible work with `io_get_next_work()`, serialize hashed work via `hash->map`, submit work, enqueue linked work, and move between busy/free lists. Creation can happen directly or through task_work retry continuations. Exit sets the exit bit, cancels pending creation task_work, wakes workers, waits for refs, cancels pending work, removes hotplug state, and frees resources.

## Dependencies
The file depends on task_work, io threads, scheduler signals, cpuset/cpu hotplug, RCU nulls lists, raw spinlocks, wait queues, io_uring work submission/free helpers, and shared `io_wq_hash` state.

## Integration Points
io_uring request submission queues blocking work through `io_wq_enqueue()`. Cancellation in `cancel.c` calls `io_wq_cancel_cb()`. Scheduler hooks call worker running/sleeping functions for PF_IO_WORKER tasks. Ring/task teardown calls exit APIs.

## Risks
Concurrency is the main risk: worker refs, task_work creation retries, free/busy list transitions, hashed work stalls, and cancellation of pending versus running work all race with exit. Hashed work must clear hash bits and wake stalled waiters exactly once. Worker creation failure must cancel orphaned pending work if no workers exist.

## Test/Build Signals
`subsys_initcall(io_wq_init)` registers CPU hotplug state. Runtime stress tests should cover bounded/unbounded saturation, hashed serialization, cancellation of pending/running work, task exit, CPU hotplug/affinity changes, and worker creation failure paths.
