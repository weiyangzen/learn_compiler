# Research: sources/linux/io_uring/wait.h

## Purpose
Declares CQ wait helpers, wait argument state, and inline CQ event-count accessors.

## Important APIs/Data Structures
Defines `IO_CQ_WAKE_INIT` and `IO_CQ_WAKE_FORCE` wake thresholds. `struct ext_arg` holds extended wait arguments: args size, timespec, signal mask pointer, minimum time, and booleans for timeout and iowait. Declares `io_cqring_wait`, `io_run_task_work_sig`, and overflow flush helpers. Inline helpers compute kernel/user-visible CQ event counts and apply an acquire read barrier.

## Control Flow
Wait callers fill `ext_arg`, then call `io_cqring_wait`. Wake and task_work paths use threshold constants to decide when to wake a sleeping submitter.

## Dependencies
Includes io_uring types and depends on `struct io_rings` layout from core headers.

## Integration Points
Used by enter/wait code, task_work wake logic in `tw.c`, and CQ overflow management.

## Risks
Wake threshold constants are coupled to task_work wake batching. CQ event helpers rely on memory ordering; removing `smp_rmb` can expose stale CQEs to waiters.

## Test/Build Signals
Build confirms CQ ring field access. Runtime signals include CQ wait thresholds, forced wakeups, user-visible event counts, and overflow flush behavior.
