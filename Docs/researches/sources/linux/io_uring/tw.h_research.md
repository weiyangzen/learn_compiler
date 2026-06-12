# Research: sources/linux/io_uring/tw.h

## Purpose
Declares task_work helpers and inline policy for normal versus local io_uring task_work execution.

## Important APIs/Data Structures
Defines `IO_LOCAL_TW_DEFAULT_MAX`. `io_should_terminate_tw` determines cancellation when the current task is exiting, is a kernel fallback thread, or ring refs are dying. Declares task_work add/run/fallback APIs. Inline helpers include `__io_req_task_work_add`, `io_req_task_work_add`, `io_run_task_work`, `io_local_work_pending`, `io_task_work_pending`, `io_tw_lock`, `io_allowed_defer_tw_run`, and `io_allowed_run_tw`.

## Control Flow
Request completion calls `io_req_task_work_add`, which chooses local work for `IORING_SETUP_DEFER_TASKRUN` rings and normal task_work otherwise. Wait/submit paths call run helpers to drain pending work and honor cancellation conditions.

## Dependencies
Includes scheduler, percpu-refcount, and io_uring type headers. Depends on Linux task_work and notify-signal behavior.

## Integration Points
Used across poll, rw, timeout, wait, SQPOLL, and core completion paths. It is the common scheduling contract for deferred request completion.

## Risks
The inline `io_run_task_work` has special PF_IO_WORKER and notify-signal behavior; changing it can break io-wq completion delivery. `io_tw_lock` is currently a lockdep assertion hook and assumes callers already hold `uring_lock`.

## Test/Build Signals
Build confirms all task_work users see consistent inlines. Runtime signals include normal task_work delivery, deferred task-run delivery, PF_IO_WORKER completion, and signal interruption behavior.
