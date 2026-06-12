# Research: sources/linux/io_uring/wait.c

## Purpose
Implements waiting for completion queue events, including timeout/min-timeout handling, signal-aware task_work running, NAPI integration, and overflow flushing.

## Important APIs/Data Structures
Uses `struct io_wait_queue` from core io_uring types and `struct ext_arg` from `wait.h`. Public APIs implemented here include `io_run_task_work_sig` and `io_cqring_wait`. Internal helpers manage wake functions, current pending I/O detection, hrtimer wakeups, and schedule loops.

## Control Flow
`io_cqring_wait` prepares wait state, parses extended timeout/sigmask/iowait arguments supplied by the caller, flushes local and normal task_work, checks CQ event counts, arms hrtimers for min/general timeouts, runs NAPI busy-polling when enabled, sleeps on the CQ wait queue, and returns on enough events, timeout, signal, or error. Wake callbacks avoid flushing overflow directly and wake if enough CQEs or work exists.

## Dependencies
Depends on scheduler/signal APIs, hrtimers/time namespaces, NAPI helpers, wait queue primitives, and core CQ ring event helpers.

## Integration Points
Called by io_uring enter/wait paths. Uses task_work helpers from `tw.h` and exposes event-count helpers through `wait.h`.

## Risks
Lost wakeups, signal handling, timeout conversion, and CQ overflow interactions are key risks. Waiters must observe task_work and CQ tail updates with correct barriers, and min-timeout behavior must not sleep past ready work.

## Test/Build Signals
Build validates wait helper signatures and hrtimer usage. Runtime signals include waiting with min events, absolute/relative timeout, min-timeout, signal interruption, NAPI busy-poll, overflow CQEs, and pending task_work.
