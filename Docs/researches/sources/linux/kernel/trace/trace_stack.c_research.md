# Research: sources/linux/kernel/trace/trace_stack.c

## Purpose
`trace_stack.c` implements the kernel stack tracer. It records the largest observed kernel stack usage via an ftrace callback, exposes the maximum stack size and saved call stack through tracefs, supports ftrace filters, and provides a sysctl to enable or disable tracing.

## Important APIs/Data Structures
- `STACK_TRACE_ENTRIES` limits saved stack frames.
- `stack_dump_trace[]`, `stack_trace_index[]`, `stack_trace_nr_entries`, and `stack_trace_max_size` store the current maximum stack snapshot.
- `stack_trace_max_lock` protects maximum stack data; per-CPU `disable_stack_tracer` prevents recursion.
- `trace_ops` is the ftrace callback registration for `stack_trace_call()`.
- File operations expose `stack_max_size`, `stack_trace`, and optional `stack_trace_filter`.
- `stack_trace_sysctl()` backs `/proc/sys/kernel/stack_tracer_enabled`.

## Control Flow
When enabled, ftrace calls `stack_trace_call()` on function entry. The callback disables preemption, increments the per-CPU recursion guard, checks RCU watching, adjusts the traced IP, and calls `check_stack()` with the address of a local stack variable.

`check_stack()` computes current stack usage, ignores non-task stacks and NMI context, locks the maximum state, and updates the saved maximum when the new usage is larger. It captures a stack trace, skips tracer frames, scans the actual stack to map return addresses to stack offsets, accounts for architectures that save return addresses after locals, and panics on task stack-end corruption after printing the maximum stack.

Tracefs seq_file readers print a header and one row per saved frame under the lock. Writing `stack_max_size` resets or overrides the maximum while disabling recursion locally. Boot parameter `stacktrace` enables the tracer and optional `_filter=` text before `device_initcall()` creates files and registers ftrace.

## Dependencies
The file depends on ftrace, stacktrace capture, task stack helpers, security lockdown, seq_file, uaccess, sysctl, boot setup parsing, tracefs creation helpers, and optional dynamic ftrace filter APIs.

## Integration Points
Users enable the tracer through the `stacktrace` boot parameter or `kernel.stack_tracer_enabled` sysctl. Tracefs files report the current maximum stack and allow ftrace filter control. Ftrace invokes `stack_trace_call()` when registered.

## Risks
- The ftrace callback runs in sensitive contexts; recursion guards, preemption control, and RCU checks are required to avoid deadlocks and invalid stack unwinds.
- Stack offset mapping is architecture-sensitive and depends on return address placement.
- `stack_trace_max_size` updates are global and protected by an arch spinlock with IRQs disabled.
- The tracer does not handle interrupt stacks, so maximums are for task stacks only.
- Security lockdown can block reading stack symbols through tracefs.

## Test/Build Signals
Build coverage depends on ftrace, stacktrace, sysctl, and optional `CONFIG_DYNAMIC_FTRACE`. Runtime signals are the presence of `stack_max_size`, `stack_trace`, `stack_trace_filter`, and `/proc/sys/kernel/stack_tracer_enabled`, plus increasing maximum stack rows after enabling the tracer.
