# Research: sources/linux/kernel/exit.h

## Purpose
This header defines the private wait-state structures and prototypes shared by exit and wait implementation code. It is a compact interface for preparing and executing kernel wait operations.

## Important APIs and Data Structures
`struct waitid_info` carries the pid, uid, status, and cause reported by `waitid`. `struct wait_opts` carries the selected pid type and pid, wait flags, optional status/rusage/info outputs, a wait-queue entry, and the current no-task error. Declared APIs are `pid_child_should_wake()`, `__do_wait()`, and `kernel_waitid_prepare()`.

## Control Flow
Callers initialize or prepare a `wait_opts`, attach its `child_wait` entry to the current signal wait queue, and pass it to `__do_wait()` or the higher-level wait helpers in `exit.c`. `notask_error` starts as `-ECHILD` and is cleared when an eligible child may later produce a wait event.

## Dependencies
The header depends on pid types, `struct pid`, `struct rusage`, wait queues, and task structures supplied by included kernel headers in users of this header. It is included by `exit.c` for the local wait implementation.

## Integration Points
`exit.c` uses this header for syscall-backed waits and kernel wait helpers. Wakeup filtering uses `pid_child_should_wake()` to decide whether a child event should wake a sleeping waiter.

## Risks
Because `wait_opts` is passed through multiple lock-dropping paths, its fields must remain initialized for the selected wait mode. Mis-setting `wo_type`, `wo_pid`, or `wo_flags` can produce missed wakeups, wrong `-ECHILD` results, or waiting on the wrong pid namespace object.

## Test and Build Signals
Build signals are straightforward: the header must agree with `exit.c` function definitions and wait-queue types. Runtime signals are observed through `waitid`, `wait4`, `waitpid`, and kernel waits returning the expected pid, status, rusage, or `-ECHILD`/restart behavior.
