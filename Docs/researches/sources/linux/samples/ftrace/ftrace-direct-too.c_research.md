# Research: sources/linux/samples/ftrace/ftrace-direct-too.c

## Purpose

Second ftrace direct-call sample that hooks `handle_mm_fault()` and logs fault-related arguments through a direct trampoline.

## Important APIs and Data Structures

Uses `my_direct_func(struct vm_area_struct *, unsigned long, unsigned int, struct pt_regs *)`, architecture trampolines preserving multiple arguments, `ftrace_set_filter_ip()`, `register_ftrace_direct()`, and `unregister_ftrace_direct()`.

## Control Flow

Init sets the ftrace filter to `handle_mm_fault` and registers `my_tramp`. The trampoline passes the original fault arguments to `my_direct_func()`, which trace-prints the fault address and flag bits, then returns to the original function. Exit unregisters.

## Dependencies

Depends on ftrace direct support, memory-management symbols, architecture ABI-specific register preservation, and trace buffer availability.

## Integration Points

Built with the direct ftrace sample group; complements `ftrace-direct.c` by demonstrating a multi-argument probed function.

## Risks

`handle_mm_fault()` is performance-sensitive and can be called in delicate contexts; incorrect trampoline argument preservation can corrupt faults; trace volume may be high under memory pressure.

## Test and Build Signals

Build with `CONFIG_SAMPLE_FTRACE_DIRECT`. Runtime validation is trace output during page faults and clean module unload.
