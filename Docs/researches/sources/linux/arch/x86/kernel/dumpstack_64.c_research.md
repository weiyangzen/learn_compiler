# Research: sources/linux/arch/x86/kernel/dumpstack_64.c

## Purpose
This file provides 64-bit x86 stack classification for task, IRQ, entry, and exception stacks, including the CEA exception-stack layout used by modern x86-64 entry code.

## Important APIs/data structures
- `exception_stack_names[]`: labels for DF, NMI, DB, MC, VC, and VC2 stacks.
- `struct estack_pages` and `estack_pages[]`: per-page metadata describing the packed exception-stack area.
- `in_exception_stack()` and `in_irq_stack()`: architecture-specific stack classifiers.
- `get_stack_info_noinstr()` and `get_stack_info()`: stack classifiers with and without instrumentation constraints.

## Control flow
- `in_exception_stack()` checks whether a stack pointer lies inside the per-CPU CEA exception-stack area, looks up the covering page descriptor, ignores guard pages, then derives stack bounds and the next stack pointer from the saved `pt_regs`.
- `in_irq_stack()` reconstructs bounds from the per-CPU IRQ stack top pointer and extracts the linked next-stack pointer stored at the top of the stack.
- `get_stack_info_noinstr()` handles task, exception, IRQ, and entry stacks without invoking instrumented helpers.
- `get_stack_info()` wraps the no-instrumentation classification with recursion tracking and unknown-stack fallback.

## Dependencies
- CPU entry-area layout macros, per-CPU exception-stack base pointer, IRQ stack pointer, and shared dumpstack helpers.

## Integration points
- Feeds the generic x86 unwinder and trace printer with stack boundaries and handoff links across x86-64 stack classes.
- Important for NMI, machine-check, SEV-ES VC, and other IST-based exception diagnostics.

## Risks
- The mapping from stack pages to exception-stack metadata must match the exact CEA layout; drift would silently break unwinding.
- Early traces before `cea_exception_stacks` initialization intentionally fail classification.

## Test/build signals
- Runtime validation shows stack labels like `NMI`, `#MC`, `#VC`, and `ENTRY_TRAMPOLINE` in 64-bit backtraces.
- Most meaningful on 64-bit kernels with IST exception paths enabled.
