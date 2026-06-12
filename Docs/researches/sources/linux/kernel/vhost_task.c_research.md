# Research: sources/linux/kernel/vhost_task.c

## Purpose

`vhost_task.c` creates and manages specialized user-worker tasks for the vhost layer. These tasks share selected process resources but run kernel-provided work functions and have explicit stop/SIGKILL handling.

## Important APIs/Data Structures

- `struct vhost_task` stores the work callback, SIGKILL callback, caller data, exit completion, flags, task pointer, and exit mutex.
- `vhost_task_create()` allocates the wrapper and creates the inactive task.
- `vhost_task_start()` wakes the new task.
- `vhost_task_wake()` wakes an existing vhost task.
- `vhost_task_stop()` requests stop, waits for exit, drops the task reference, and frees the wrapper.

## Control Flow

`vhost_task_create()` fills `kernel_clone_args` with shared VM/thread/sighand flags, no files, user-worker mode, and `vhost_task_fn()` as the thread function, then calls `copy_process()` and stores a referenced task. `vhost_task_start()` makes the task runnable.

The worker loop handles pending signals, sets interruptible state, checks the stop flag, invokes the caller's `fn()`, and schedules when no work was done. On exit it serializes with `vhost_task_stop()` using `exit_mutex`; if the task was killed rather than stopped, it marks `VHOST_TASK_FLAGS_KILLED` and calls `handle_sigkill()`. It then completes `exited` and calls `do_exit(0)`.

## Dependencies

The file depends on task cloning internals, completions, scheduler wakeups, signal handling, slab allocation, and vhost task declarations from scheduler headers.

## Integration Points

Vhost code creates these tasks, supplies the work and kill callbacks, starts them after setup, wakes them for new work, and stops them during teardown. The stop path guarantees the wrapper is not freed while the worker still accesses it.

## Risks

Stop and SIGKILL races are subtle and depend on `exit_mutex` plus flags. The callback must return whether it did work; returning false causes scheduling. Callers must call `vhost_task_start()` after creation and must not access `vtsk` after `vhost_task_stop()` frees it.

## Test/Build Signals

Runtime checks include create/start/stop lifecycle, wakeups after queued work, SIGKILL handling without stop, SIGKILL racing with stop, and ensuring completion waits until the worker no longer touches `struct vhost_task`.
