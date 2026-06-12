# Research: sources/linux/include/linux/unwind_deferred.h

## Purpose
This header declares deferred user-stack unwinding support and fallback stubs when user unwinding is disabled.

## Important APIs/Data Structures
Important flags are `UNWIND_PENDING` and `UNWIND_USED`. APIs include task lifecycle hooks, `unwind_user_faultable`, deferred work initialization/request/cancel, task-exit cleanup, and `unwind_reset_info`.

## Control Flow
With `CONFIG_UNWIND_USER`, callers initialize task unwind state and request deferred unwinding. `unwind_reset_info` checks atomic mask bits, preserves state if pending work remains, otherwise clears the task ID and resets cache counters. Without the config, APIs become no-op or `-ENOSYS` stubs.

## Dependencies
It depends on task work, `unwind_user.h`, and `unwind_deferred_types.h`.

## Integration Points
Tracing, profiling, and observability code can request user stack traces without doing all work immediately in fault-sensitive contexts.

## Risks
Atomic mask races and stale cache/task IDs can corrupt attribution. Callers must handle `-ENOSYS` when support is disabled.

## Test/Build Signals
Signals include builds with and without `CONFIG_UNWIND_USER`, deferred request/cancel tests, task exit cleanup, and stacktrace correctness checks.
