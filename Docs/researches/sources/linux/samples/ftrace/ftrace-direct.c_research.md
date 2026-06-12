# Research: sources/linux/samples/ftrace/ftrace-direct.c

## Purpose

ftrace direct-call sample that patches calls to `wake_up_process()` through an architecture-specific trampoline invoking `my_direct_func()`.

## Important APIs and Data Structures

Defines `my_direct_func(struct task_struct *)`, per-architecture `my_tramp` assembly, `struct ftrace_ops direct`, `ftrace_set_filter_ip()`, `register_ftrace_direct()`, and `unregister_ftrace_direct()`.

## Control Flow

Init filters the ftrace ops to `wake_up_process` and registers a direct trampoline. When that function is traced, the trampoline preserves required registers, calls `my_direct_func()` to trace-print the task name/pid, and returns to the original path. Exit unregisters the direct trampoline.

## Dependencies

Depends on dynamic ftrace direct support and architecture-specific calling convention assembly for RISC-V, x86-64, s390, arm64, LoongArch, and PowerPC.

## Integration Points

Built by `CONFIG_SAMPLE_FTRACE_DIRECT`; illustrates direct ftrace hooks with lower overhead than normal callback-list dispatch.

## Risks

Trampoline assembly must preserve ABI-required registers and return to the correct address; tracing scheduler wakeups is hot and can generate large trace output; unsupported architectures lack a trampoline block.

## Test and Build Signals

Build under supported architectures with sample ftrace direct enabled. Runtime signal is trace output for wakeups and successful unregister on module unload.
