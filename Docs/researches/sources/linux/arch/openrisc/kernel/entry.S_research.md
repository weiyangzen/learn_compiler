# Research: sources/linux/arch/openrisc/kernel/entry.S

## Purpose
Primary OpenRISC exception and syscall entry assembly. It saves processor state, dispatches traps and syscalls, and drives the return-to-user slow paths.

## Important APIs/Data Structures
- data structures/types: `struct for`
- macros/constants: `DISABLE_INTERRUPTS`, `ENABLE_INTERRUPTS`, `TRACE_IRQS_OP`, `TRACE_IRQS_SAVE`, `TRACE_IRQS_OFF`, `TRACE_IRQS_ON`, `TRACE_IRQS_ON_SYSCALL`, `TRACE_IRQS_OFF_ENTRY`, `RESTORE_ALL`, `EXCEPTION_ENTRY`
- assembly labels: `handler`, `jmp`, `jr`, `lhs`, `lhz`, `lws`, `lwz`, `sh`, `sw`, `align_end`

## Control Flow
The assembly path saves machine state on exception or syscall entry, classifies the cause, dispatches to syscall or trap helpers, runs trace/work checks, and finally restores registers for kernel or user return.

## Dependencies
- Direct includes: `linux/linkage.h`, `linux/pgtable.h`, `asm/processor.h`, `asm/unistd.h`, `asm/thread_info.h`, `asm/errno.h`, `asm/spr_defs.h`, `asm/page.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Entry code is register-layout-sensitive; any mismatch with `asm-offsets`, work flags, or syscall numbering can break interrupts, tracing, and return-to-user handling in ways that are hard to debug.

## Test/Build Signals
The main build signal is successful assembly plus boot/runtime exercise of the relevant path, since most defects surface only when the generated image executes on hardware or emulation.
