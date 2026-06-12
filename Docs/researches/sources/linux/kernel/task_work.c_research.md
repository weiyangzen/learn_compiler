# Research: sources/linux/kernel/task_work.c

## Purpose
`task_work.c` implements per-task deferred callbacks that run at safe task transition points such as return to user mode, signal notification, guest entry, or task exit.

## Important APIs/data structures
- `task_work_add()` queues a `struct callback_head` on `task->task_works`.
- `task_work_cancel_match()`, `task_work_cancel_func()`, and `task_work_cancel()` remove queued callbacks.
- `task_work_run()` flushes the current task's pending callbacks.
- `work_exited` is a sentinel used once an exiting task can no longer accept new work.
- Under `CONFIG_IRQ_WORK`, `irq_work_NMI_resume` helps notify current task work from NMI context for `TWA_NMI_CURRENT`.

## Control flow
Adding work uses a lockless LIFO compare-exchange loop on `task->task_works`; if the list is already `work_exited`, it returns `-ESRCH`. After insertion, the selected notification mode sets resume or signal flags, sends an interrupt-like notification, or does nothing. Cancellation takes `task->pi_lock`, walks the list, and uses compare-exchange on the matched link. Running work atomically detaches the list, marks `work_exited` for exiting tasks only when no work remains, synchronizes with cancellation via `pi_lock`, then invokes callbacks with reschedule points between them.

## Dependencies
The file depends on task structures, callback heads, atomic compare-exchange, `pi_lock`, notify-resume and notify-signal flags, KASAN auxiliary stack recording, and optional IRQ work.

## Integration points
Core exit and return-to-user paths call `task_work_run()`. Filesystems, io_uring, futex, tracing, and other subsystems can queue task-local callbacks through `task_work_add()` when work must run in task context.

## Risks
The queue is LIFO, so callers must not assume FIFO ordering. A callback can enqueue more work while `task_work_run()` is flushing. NMI notification is valid only for `current` and requires `CONFIG_IRQ_WORK`; otherwise `task_work_add()` returns `-EINVAL`. Callers must handle `-ESRCH` for exiting tasks and provide alternate cleanup if needed.

## Test/build signals
Build variants depend on `CONFIG_IRQ_WORK`. Runtime correctness is usually exercised indirectly by return-to-user and task-exit tests in subsystems that use task work. KASAN auxiliary stack capture helps diagnose lifetime bugs for non-NMI work items.
