# Research: sources/linux/arch/arc/kernel/entry-compact.S

## Purpose
Implements ARCompact interrupt vectors, exception entry, and ARCompact-specific return paths, including optional dual interrupt-level handling.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file installs branch-based vector stubs, handles level 1 and optional level 2 IRQs, routes protection faults either to page-fault or misaligned-access handlers, includes shared syscall/trap logic from `entry.S`, and restores state according to ARCompact interrupt nesting rules.

## Dependencies
- Includes: <linux/errno.h>, <linux/linkage.h>	/* {ENTRY,EXIT} */, <asm/entry.h>, <asm/irqflags.h>, "entry.S"

## Integration Points
Selected only for `CONFIG_ISA_ARCOMPACT` builds. It is tightly coupled to `thread_info`, `pt_regs`, and the C helpers that consume saved trap state.

## Risks
The nested IRQ and fake-RTIE logic is subtle. Preemption accounting, delay-slot corner cases, and mixed L1/L2 returns are all architecture-specific failure points.

## Test/Build Signals
Exercised on every ARCompact interrupt, exception, and syscall; compile-time and runtime failures both surface quickly.
