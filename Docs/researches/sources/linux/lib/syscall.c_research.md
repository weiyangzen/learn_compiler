# Research: sources/linux/lib/syscall.c

## Purpose
`syscall.c` reports the current system-call state of a task. It is intended for diagnostics that need to know whether a blocked task is in a syscall and, if so, which number, arguments, stack pointer, and instruction pointer are active.

## Important APIs/Data Structures
- `task_current_syscall()` is the public API.
- `collect_syscall()` performs register extraction while holding a task stack reference.
- The output is `struct syscall_info`, with stack pointer and `data.nr`, `data.args[]`, and `data.instruction_pointer`.

## Control Flow
For the current task, `task_current_syscall()` directly calls `collect_syscall()`. For another task, it reads the task state, waits for the task to become inactive, collects syscall info, then waits again and compares the context-switch count to ensure the task stayed blocked. `collect_syscall()` uses `try_get_task_stack()`, reads `pt_regs`, fills stack and instruction pointers, obtains the syscall number, conditionally copies six syscall arguments, releases the stack, and returns status.

## Dependencies
The file depends on scheduler task state, task stack lifetime helpers, ptrace register access, architecture syscall helpers, and `wait_task_inactive()`.

## Integration Points
Debugging and proc-style task reporting code can use this to inspect blocked tasks without relying on unsafe user register-set access while a syscall is in progress.

## Risks
The result is race-sensitive for non-current tasks; `-EAGAIN` means the target changed state or stack/registers could not be stably inspected. If a task has no stack, the function reports syscall number `-1` rather than an error. Architecture syscall helpers determine exactly which registers are meaningful.

## Test/Build Signals
Tests should cover current-task inspection, a task blocked in a syscall, a task blocked in a non-syscall exception path, and a target that wakes during inspection. Architecture build coverage is important because `asm/syscall.h` provides the register interpretation.
