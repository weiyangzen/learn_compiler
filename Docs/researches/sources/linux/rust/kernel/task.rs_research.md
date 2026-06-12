# Research: sources/linux/rust/kernel/task.rs

## Purpose
This file wraps Linux `struct task_struct` and current-task access for Rust kernel code. It exposes common task properties, task wakeup, pid namespace access, UID helpers, and a Rust equivalent of `might_sleep`.

## Important APIs/data structures
`Task` is a transparent wrapper around `Opaque<bindings::task_struct>`. `CurrentTask` wraps `Task` plus `NotThreadSafe` to encode current-context lifetime rules. The `current!` macro returns a scoped current-task reference. `Pid` and `Kuid` wrap process and user identifiers. Constants expose task sleep states and `MAX_SCHEDULE_TIMEOUT`.

## Control flow
`Task::current_raw` calls `get_current`; `Task::current` casts it to `CurrentTask` inside a temporary deref wrapper. Accessors read stable fields or call C helpers for UID, signal state, pid namespaces, tgid, and wakeup. `CurrentTask::mm`, `active_pid_ns`, and `group_leader` use stronger current-task invariants to avoid extra refcounting or RCU. `AlwaysRefCounted` increments and decrements task references with `get_task_struct` and `put_task_struct`.

## Dependencies
The file depends on task, signal, scheduler, UID, namespace, and current-user namespace bindings; `MmWithUser`; `PidNamespace`; `ARef`; `Opaque`; `NotThreadSafe`; and prelude FFI types.

## Integration points
`CondVar` uses task sleep-state constants and `current!().signal_pending()`. Refcounted task storage uses `ARef<Task>`. User and namespace code can use `CurrentTask`-scoped APIs for current mm and active pid namespace.

## Risks
`CurrentTask` references must not escape the task context in which they were created; the comments explicitly include returning to userspace, `release_task`, `begin_new_exec`, and `kthread_use_mm` context changes. Non-current task namespace access requires refcounted APIs. Incorrect raw pointer use from `current_raw` or unsafe `Task::current` can break these guarantees.

## Test/build signals
Examples cover PID lookup and storing an `ARef<Task>`. Build signals include availability of scheduler, UID, pid namespace, and refcount bindings, plus `CONFIG_DEBUG_ATOMIC_SLEEP` behavior for `might_sleep`.
