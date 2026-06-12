# Research: sources/linux/kernel/trace/trace_syscalls.c

## Purpose

`trace_syscalls.c` builds the ftrace/perf event layer for syscall entry and exit tracepoints. It maps syscall numbers to generated `struct syscall_metadata`, defines event fields and print formats, records syscall arguments/return values into trace buffers, and optionally copies selected user-space pointer arguments into dynamic trace data.

## Important APIs/Data Structures

- `syscall_nr_to_meta()`, `get_syscall_name()`, and `init_ftrace_syscalls()` provide metadata lookup and initialization.
- `event_class_syscall_enter` and `event_class_syscall_exit` describe the trace event classes.
- `ftrace_syscall_enter()` and `ftrace_syscall_exit()` emit ring-buffer events.
- `syscall_enter_register()` and `syscall_exit_register()` dispatch ftrace and perf registration operations.
- `struct syscall_user_buffer` wraps `trace_user_buf_info` for faultable user memory capture.
- `struct syscall_args` tracks up to `SYSCALL_FAULT_MAX_CNT` copied user pointers.

## Control Flow

At boot, `init_ftrace_syscalls()` walks `NR_syscalls`, obtains each architecture syscall address with `arch_syscall_addr()`, finds matching metadata through kallsyms, and stores it in either a dense array or sparse xarray. Event initialization calls `init_syscall_trace()`, which marks faultable syscall arguments, creates print formats, and initializes raw trace events.

When a syscall entry event is enabled, `reg_event_syscall_enter()` installs `ftrace_syscall_enter()` on the `sys_enter` tracepoint and records the per-trace-array event file. The handler validates the syscall number, fetches arguments, optionally copies user strings/arrays through the trace user buffer, reserves an event record, stores static arguments and dynamic data locations, then commits the buffer. Exit tracing follows the same registration pattern but records only syscall number and return value. Perf paths use bitmaps and global refcounts to multiplex enabled syscall events into perf buffers and BPF calls.

## Dependencies

The file depends on syscall metadata from `trace/syscall.h`, syscall tracepoints from `trace/events/syscalls.h`, ftrace/perf/BPF helpers, xarray support, architecture syscall accessors, ring-buffer event APIs, and local tracing helpers from `trace.h` and `trace_output.h`.

## Integration Points

It integrates with tracefs event registration, perf event registration, BPF syscall programs, architecture syscall tables, user memory fault-buffer infrastructure, and trace event field/filter generation. `check_faultable_syscall()` is the policy point deciding which syscall user pointers are copied into event payloads.

## Risks

User-memory capture is deliberately bounded but still depends on correct size-argument selection and on RCU-protected teardown of the global buffer. Refcounting for ftrace and perf entry paths must stay balanced or syscall tracepoints can remain registered or be removed too early. Sparse syscall architectures rely on xarray metadata correctness. The special `openat` formatting path can diverge from generic syscall formatting if argument metadata changes.

## Test/Build Signals

Build coverage should include configurations with and without `CONFIG_PERF_EVENTS`, `CONFIG_HAVE_SPARSE_SYSCALL_NR`, and compat syscall filtering. Runtime signals include enabling `syscalls:sys_enter_*` and `syscalls:sys_exit_*`, checking copied strings for known file syscalls, exercising perf/BPF syscall events, and verifying tracepoint unregister removes handlers when refcounts reach zero.
