# Research: sources/linux/include/linux/task_work.h

## Purpose
Declares the task-work mechanism used to queue callbacks that run in the context of a specific task.

## Important APIs/Data Structures
`task_work_func_t` is a callback taking `struct callback_head *`. `init_task_work()` assigns the callback. `enum task_work_notify_mode` selects notification style, including resume, signal, signal without IPI, and current-task NMI modes. APIs include `task_work_pending()`, `task_work_add()`, cancel helpers, `task_work_run()`, and `exit_task_work()`.

## Control Flow
Producers initialize a callback head and add it to a task with a notification mode. Later, task-exit or return-to-user paths call `task_work_run()` to drain pending callbacks. Cancel helpers remove queued callbacks by predicate or function.

## Dependencies
The header depends on list infrastructure and scheduler task definitions, especially `task_struct::task_works`.

## Integration Points
File cleanup, io_uring, ptrace-like task context work, and exit paths use this API when work must execute on the owning task rather than a generic worker.

## Risks
Callbacks run in task context and can interact with exit, signals, and locking. `task_work_pending()` is a lockless `READ_ONCE()` check, so callers still need correct synchronization for list mutation and cancellation.

## Test/Build Signals
Tests should cover add-run ordering, cancellation by function and matcher, exit-path draining, and notification behavior for signal and resume modes. Build failures often indicate missing callback-head or scheduler definitions.
