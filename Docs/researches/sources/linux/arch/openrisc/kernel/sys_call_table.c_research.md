# Research: sources/linux/arch/openrisc/kernel/sys_call_table.c

## Purpose
Defines the OpenRISC syscall table bindings and the small macro-level overrides for clone/fork/mmap entry points.

## Important APIs/Data Structures
- macros/constants: `__SYSCALL`, `__SYSCALL_WITH_COMPAT`, `sys_mmap2`, `sys_clone`, `sys_clone3`, `sys_fork`

## Control Flow
Macro expansion maps syscall numbers to implementation symbols and bakes the resulting array into the architecture syscall-dispatch path.

## Dependencies
- Direct includes: `linux/syscalls.h`, `linux/signal.h`, `linux/unistd.h`, `asm/syscalls.h`, `asm/syscall_table_32.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. Syscall smoke tests and trace output are good runtime checks because this table is only meaningful when paired with the entry assembly.
