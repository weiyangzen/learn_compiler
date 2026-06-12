# Research: sources/linux/io_uring/sqpoll.h

## Purpose
Defines submission-queue polling shared state and declares SQPOLL lifecycle/control functions.

## Important APIs/Data Structures
`struct io_sq_data` stores refs, park count, lock, attached context list, RCU thread pointer, wait queue, idle time, CPU, creator pid/tgid, accumulated work time, state bits, and exit completion. `sqpoll_task_locked` safely dereferences the thread under `sqd->lock`.

## Control Flow
Callers create SQ offload during ring setup, park/unpark around list or affinity changes, stop/put during teardown, and wait for SQ space via `io_sqpoll_wait_sq`.

## Dependencies
Relies on task structs, refcounts, atomics, mutexes, RCU, wait queues, completions, and `struct io_ring_ctx`/`io_uring_params`.

## Integration Points
Used by `sqpoll.c`, `register.c` for io-wq affinity/limits and ring resize parking, and core ring teardown/setup code.

## Risks
The lock annotation expectations around `sqpoll_task_locked` must be preserved. Mismanaged refs or park counts can deadlock teardown or leave an SQ thread running after ring destruction.

## Test/Build Signals
Build signal is correct declarations for setup/register integration. Runtime signals include SQPOLL setup, attach, park/unpark, affinity changes, and cleanup.
