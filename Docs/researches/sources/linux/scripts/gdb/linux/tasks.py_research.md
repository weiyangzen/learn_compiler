# Research: sources/linux/scripts/gdb/linux/tasks.py

## Purpose
`tasks.py` provides GDB helpers for enumerating Linux tasks, finding a task by PID, and resolving `thread_info`.

## Important APIs/Data Structures
The file caches `struct task_struct` and `struct thread_info`. It exposes `task_lists()`, `get_task_by_pid(pid)`, and `get_thread_info(task)`. Registered GDB interfaces are `$lx_task_by_pid`, `lx-ps`, `$lx_thread_info`, and `$lx_thread_info_by_pid`.

## Control Flow
`task_lists()` starts at `init_task`, iterates each thread group's `signal.thread_head`, yields every thread, then follows the global `tasks` list until it returns to `init_task`. `get_task_by_pid()` linearly searches this generator. `get_thread_info()` supports both embedded `thread_info` as the first `task_struct` field and stack-based `thread_info`.

## Dependencies
The module depends on GDB symbols and `linux.lists` plus `linux.utils.container_of()`. It assumes normal task-list and thread-list invariants.

## Integration Points
`proc.py` uses `get_task_by_pid()` for mount namespace reporting. The registered functions support ad hoc debugger expressions and command-line process listing.

## Risks
Task traversal can fail or loop incorrectly if list links are corrupted, if debugging a partially initialized kernel, or if live task lists mutate during inspection. PID lookup is linear and returns the first matching task PID.

## Test/Build Signals
Run `lx-ps` and compare with `/proc` or known task state. Validate `$lx_task_by_pid(1)`, `$lx_thread_info($lx_task_by_pid(1))`, and `$lx_thread_info_by_pid(1)` on kernels using both supported `thread_info` layouts.
