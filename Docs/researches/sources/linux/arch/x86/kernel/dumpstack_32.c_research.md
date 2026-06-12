# Research: sources/linux/arch/x86/kernel/dumpstack_32.c

## Purpose
This file provides 32-bit x86 stack-type naming and stack classification for hardirq, softirq, entry-trampoline, and double-fault stacks.

## Important APIs/data structures
- `stack_type_name()`: maps `enum stack_type` values to readable labels on 32-bit x86.
- `in_hardirq_stack()`, `in_softirq_stack()`, and `in_doublefault_stack()`: identify architecture-specific auxiliary stacks and populate `struct stack_info`.
- `get_stack_info()`: composite classifier with recursion detection.

## Control flow
- `get_stack_info()` checks the task stack first, then rejects non-current tasks for special-stack lookup, then tests entry, hardirq, softirq, and double-fault stacks in order.
- For software IRQ stacks, the helper treats the stack base as a stored link to the next stack and allows `end` as a valid empty-stack pointer.
- For the double-fault stack, it locates the per-CPU double-fault area in the CPU entry area and uses the current TSS stack pointer as the next stack link.
- Recursion detection uses `visit_mask` to stop cyclic walks and emit a one-time warning.

## Dependencies
- Per-CPU hardirq/softirq stack pointers, CPU entry-area support, and double-fault stack declarations.
- Shared helpers from `dumpstack.c`.

## Integration points
- Consumed by the generic x86 dumpstack walker to print backtraces that cross 32-bit interrupt and exception stacks.

## Risks
- The next-stack pointers for software stacks rely on exact low-level IRQ stack layout conventions.
- Misclassification can cause recursive or truncated traces, especially around nested IRQ and double-fault conditions.

## Test/build signals
- Runtime signal is correct labeling such as `IRQ`, `SOFTIRQ`, `ENTRY_TRAMPOLINE`, and `#DF` in 32-bit backtraces.
- Effective testing requires 32-bit x86 and fault/interrupt stack transitions.
