# Research: sources/linux/io_uring/sqpoll.c

## Purpose
Implements submission queue polling, where a kernel io thread monitors SQ entries and submits work on behalf of userspace, optionally shared by attached rings.

## Important APIs/Data Structures
`struct io_sq_data` is defined in `sqpoll.h` and tracks thread state, refs, context list, wait queue, CPU, idle timeout, and work time. Internal constants cap SQ entries and task_work processed per loop. Public APIs include `io_sq_offload_create`, `io_sq_thread_finish`, `io_sq_thread_stop`, `io_sq_thread_park`, `io_sq_thread_unpark`, `io_put_sq_data`, `io_sqpoll_wait_sq`, `io_sqpoll_wq_cpu_affinity`, and `io_sq_cpu_usec`.

## Control Flow
Creation validates SQPOLL/attach parameters, checks security and CPU affinity, allocates or attaches `io_sq_data`, links the ring, creates the io thread, and allocates its task context. The SQ thread loops over attached contexts, submits available SQEs, performs IOPOLL, runs capped task_work, performs NAPI busy-polling, and sleeps after idle timeout while setting `IORING_SQ_NEED_WAKEUP`. Park/unpark coordinates ring list changes and affinity updates; stop signals exit and waits for completion.

## Dependencies
Depends on core submission (`io_submit_sqes`), task context allocation, cancellation, NAPI, IOPOLL from `rw.c`, Linux io threads, credentials, audit, security hooks, cpuset/cpu affinity, and wait queues.

## Integration Points
Ring setup calls `io_sq_offload_create`; teardown calls `io_sq_thread_finish`; registration updates io-wq affinity through `io_sqpoll_wq_cpu_affinity`; wait paths may call `io_sqpoll_wait_sq` when SQ is full.

## Risks
Thread lifecycle, park counts, RCU thread pointer, and ctx list locking are race-sensitive. Attached rings must share the same tgid. Exiting SQPOLL threads must cancel outstanding work and leave wake flags for userspace.

## Test/Build Signals
Build validates io thread and security API use. Runtime signals include SQPOLL ring creation, attached WQ rings, CPU affinity validation, idle wakeups, ring teardown, IOPOLL under SQPOLL, and task_work draining on exit.
