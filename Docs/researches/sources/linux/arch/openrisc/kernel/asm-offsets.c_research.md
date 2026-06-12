# Research: sources/linux/arch/openrisc/kernel/asm-offsets.c

## Purpose
Generates C-to-assembly offset constants for OpenRISC task, thread, and register structures.

## Important APIs/Data Structures
- functions: `main`
- data structures/types: `struct task_struct`, `struct thread_info`, `struct pt_regs`
- macros/constants: `COMPILE_OFFSETS`

## Control Flow
The build runs this program, which emits numeric offsets and sizes through the kbuild `DEFINE`/`OFFSET` macros for later inclusion by assembly sources.

## Dependencies
- Direct includes: `linux/signal.h`, `linux/sched.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/types.h`, `linux/ptrace.h`, `linux/mman.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `main`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. A particularly important signal is regeneration of `asm-offsets.h` followed by successful assembly of entry and boot code that consumes those offsets.
