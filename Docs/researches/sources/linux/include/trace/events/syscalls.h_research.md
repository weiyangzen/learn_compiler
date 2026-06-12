# Research: sources/linux/include/trace/events/syscalls.h

## Purpose
This header defines raw syscall entry and exit tracepoints. It exposes syscall number, six raw arguments on entry, and syscall number plus return value on exit for architectures that enable syscall tracepoints.

## Important APIs/data structures
The generated events are `raw_syscalls:sys_enter` and `raw_syscalls:sys_exit`, implemented with `TRACE_EVENT_SYSCALL()`. `sys_enter` records `id` and an array of six unsigned long arguments filled by `syscall_get_arguments(current, regs, args)`. `sys_exit` records the syscall number from `syscall_get_nr(current, regs)` and the return value. Both events are flagged with `TRACE_EVENT_FL_CAP_ANY`.

## Control flow
Architecture syscall entry code calls the generated entry tracepoint with `struct pt_regs *` and syscall ID. Exit code calls the exit tracepoint with registers and return value. Registration and unregistration are handled by `syscall_regfunc` and `syscall_unregfunc`.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<asm/ptrace.h>`, and `<asm/syscall.h>`. All event definitions are gated by `CONFIG_HAVE_SYSCALL_TRACEPOINTS`. `TRACE_INCLUDE_FILE` is set to `syscalls` while `TRACE_SYSTEM` is `raw_syscalls`.

## Integration points
These events integrate with tracingfs, perf, strace-like BPF programs, audit/observability tooling, and architecture syscall tracing hooks. They are intentionally raw and architecture-shaped rather than decoded per syscall.

## Risks
Arguments are raw machine words; consumers must decode pointer arguments safely and architecture-aware. Syscall traces can expose sensitive process data such as file names through pointers when combined with user-memory reads. Event availability depends on architecture config.

## Test/build signals
Build signals include successful compilation when `CONFIG_HAVE_SYSCALL_TRACEPOINTS` is enabled and no event definitions when it is disabled. Runtime signals include `raw_syscalls/sys_enter` and `raw_syscalls/sys_exit` format files and matching entry/exit streams under syscall-heavy workloads.
