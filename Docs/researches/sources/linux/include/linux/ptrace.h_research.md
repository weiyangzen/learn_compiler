# Research: sources/linux/include/linux/ptrace.h

## Purpose
Defines core ptrace flags, permission modes, task-linking helpers, syscall reporting hooks, and architecture single-step extension points.

## Important APIs/Data Structures
Important data includes `struct syscall_info`, ptrace flags such as `PT_PTRACED`, event flags, and `PTRACE_MODE_*` constants. APIs include `ptrace_may_access()`, `ptrace_event()`, `ptrace_event_pid()`, `ptrace_init_task()`, `ptrace_release_task()`, generic peek/poke helpers, arch ptrace hooks, and syscall entry/exit reporting.

## Control Flow
Task ptrace state is owned by the running task or tracer depending on stop state. Fork initialization optionally inherits tracing and schedules SIGSTOP or jobctl stop. Event helpers notify tracer when event bits are enabled, with legacy exec SIGTRAP behavior for non-seized tracing.

## Dependencies
Includes scheduler, signal, error, bug, pid namespace, ptrace UAPI, and seccomp headers.

## Integration Points
Process tracing, strace-like tools, seccomp tracing, fork/exec/exit events, syscall entry/exit paths, and architecture register access integrate here.

## Risks
This is security-sensitive. Permission modes must select real or fs credentials correctly; pid namespace event messages have a noted attach race; architecture step hooks must be coherent with user register state.

## Test/Build Signals
Ptrace selftests, seccomp trace tests, syscall tracing, single-step/block-step architecture tests, and namespace event-message tests are key.
