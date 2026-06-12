# Research: sources/linux/arch/openrisc/kernel/traps.c

## Purpose
OpenRISC trap-handling C side: register dumps, exception diagnostics, page-fault-adjacent fixups, and emulation of selected unaligned instructions.

## Important APIs/Data Structures
- functions: `print_trace`, `print_data`, `show_stack`, `show_registers`, `die`, `unhandled_exception`, `do_fpe_trap`, `do_trap`
- data structures/types: `struct pt_regs`, `struct task_struct`, `struct exception_table_entry`
- macros/constants: `INSN_LWA`, `INSN_SWA`

## Control Flow
Trap handlers print or collect diagnostics, decide whether an exception is recoverable, emulate a few special instructions when possible, and otherwise terminate or signal the current task.

## Dependencies
- Direct includes: `linux/init.h`, `linux/sched.h`, `linux/sched/debug.h`, `linux/sched/task_stack.h`, `linux/kernel.h`, `linux/extable.h`, `linux/kmod.h`, `linux/string.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `print_trace`, `print_data`, `show_stack`, `show_registers`, `die`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
