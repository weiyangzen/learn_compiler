# Research: sources/linux/arch/x86/kernel/dumpstack.c

## Purpose
This file contains architecture-independent x86 stack-dump plumbing shared by 32-bit and 64-bit implementations. It classifies task and entry stacks, prints code bytes and RIP/EIP context, and drives multi-stack unwinding for exception diagnostics.

## Important APIs/data structures
- `in_task_stack()` and `in_entry_stack()`: stack classifiers that fill `struct stack_info`.
- `show_opcodes()`, `show_ip()`, and `show_iret_regs()`: instruction-context printers.
- `__show_trace_log_lvl()`: main multi-stack trace printer using the x86 unwinder and raw stack scanning.
- `copy_code()`: safe instruction-byte fetcher for kernel or current-user addresses.
- `exec_summary_regs`: saved register block used elsewhere in dumpstack logic.

## Control flow
- Helpers first determine whether a stack pointer belongs to the task stack or per-CPU entry stack.
- `show_opcodes()` grabs a 64-byte window around the instruction pointer, preferring kernel no-fault copies or `copy_from_user_nmi()` for the current task.
- `__show_trace_log_lvl()` initializes unwinding, iterates across linked stack regions, prints stack-type labels and register frames when they belong to the current segment, and combines unwinder-return addresses with raw stack scanning as a fallback clue source.
- The logic deliberately tolerates partial register frames created during entry/exception handling.

## Dependencies
- x86 unwinder, kallsyms, kprobes, ftrace, task-stack helpers, NMI-safe copy helpers, and CPU entry-area support.
- `get_stack_info()` and architecture-specific stack-type naming from companion files.

## Integration points
- Used by fatal exception, WARN, oops, and NMI reporting paths to render x86 stack traces.
- Shares stack-classification contracts with `dumpstack_32.c` and `dumpstack_64.c`.

## Risks
- Dumpstack code runs in fragile contexts including NMI and nested exceptions, so no-fault memory access and recursion prevention are critical.
- Raw stack scanning can emit unreliable `?` frames by design; consumers must distinguish them from unwinder-confirmed returns.

## Test/build signals
- Runtime validation is visible in oops/backtrace quality, register dumps, and opcode printing for both kernel and user faults.
- Behavior varies with unwinder, KASAN, KMSAN, and kprobe/ftrace instrumentation settings.
