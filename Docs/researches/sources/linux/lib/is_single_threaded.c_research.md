# Research: sources/linux/lib/is_single_threaded.c

## Purpose
This file implements `current_is_single_threaded()`, a helper that determines whether the current task is the only task sharing its memory map.

## Important APIs and Data Structures
- `current_is_single_threaded()` returns a boolean for the current task.
- It inspects `current`, `task->signal->live`, `task->mm`, `mm->mm_users`, and all process/thread tasks.
- It uses `for_each_process()`, `for_each_thread()`, RCU read locking, and scheduler/task flags such as `PF_KTHREAD`.

## Control Flow
The function first rejects thread groups with more than one live task. If the memory map has a single user, it returns true immediately. Otherwise it scans all non-kernel tasks under `rcu_read_lock()`, skipping the current group leader, and looks for another thread with the same `mm`. Encountering a matching `mm` exits with false; completing the scan returns true. An `smp_rmb()` handles the case where a task with `NULL` `mm` may race with CLONE_VM visibility.

## Dependencies
The file depends on scheduler headers for task, signal, and memory-map state: `<linux/sched/signal.h>`, `<linux/sched/task.h>`, and `<linux/sched/mm.h>`.

## Integration Points
Security, memory-management, and process-lifecycle code can use this helper when an operation is only safe if the current address space is not shared by another task. It is scoped to the current task and does not accept arbitrary task arguments.

## Risks
The result is inherently race-prone unless the caller holds additional synchronization preventing clone/exit or `mm` sharing changes. The full process scan can be expensive on systems with many tasks. The helper assumes current has a valid `mm`; kernel threads are not the intended callers.

## Test/Build Signals
There are no local tests. Build coverage comes from scheduler/MM configurations compiling this library. Runtime signals are callers accepting a best-effort snapshot or protecting the call with stronger lifecycle locks.
