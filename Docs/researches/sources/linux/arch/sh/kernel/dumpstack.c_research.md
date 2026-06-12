# Research: sources/linux/arch/sh/kernel/dumpstack.c

## Purpose
Implements SH stack and trace dumping helpers used in warnings, oopses, and explicit diagnostic calls.

## Important APIs/Data Structures
- Key functions: `dump_mem()`, `printk_address()`, `print_ftrace_graph_addr()`, `stack_reader_dump()`, `print_trace_address()`, `show_trace()`, `show_stack()`

## Control Flow
dump_mem() prints raw memory around a stack pointer, printk_address()/print_trace_address() format individual PCs, and show_trace()/show_stack() drive the unwinder over a task or register frame. The code includes special handling for function-graph tracing return stacks so traced call chains still print sensible logical callers.

## Dependencies
- Included headers indicate dependencies on `linux/kallsyms.h`, `linux/ftrace.h`, `linux/debug_locks.h`, `linux/sched/debug.h`, `linux/sched/task_stack.h`, `linux/kdebug.h`, `linux/export.h`, `linux/uaccess.h`, `asm/unwinder.h`, `asm/stacktrace.h`.

## Integration Points
Sits on top of asm/unwinder.h and collaborates with ftrace graph state, kallsyms symbol formatting, and the scheduler’s task stack helpers. show_stack() is a common architecture debugging entry point consumed by multiple fault paths.

## Risks
Stack dumping must tolerate partial or corrupted stacks. Bugs here can recurse during an oops or hide the true return chain, especially when ftrace graph tracing or interrupt stacks are involved.

## Test/Build Signals
- Build signals are successful linkage with the active unwinder and ftrace helpers. Runtime signals are stable stack dumps from panic/oops contexts, including traced kernels and alternate IRQ contexts.
