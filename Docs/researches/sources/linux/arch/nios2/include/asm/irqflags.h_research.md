# Research: sources/linux/arch/nios2/include/asm/irqflags.h

## Purpose
This header provides interrupt-flag save/restore primitives and local IRQ masking helpers for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`.
- Important macros and constants include `_ASM_IRQFLAGS_H`.
- The file is built around dependencies from `<asm/registers.h>`.

## Control Flow
- The source is organized around `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<asm/registers.h>`.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_irqs_disabled_flags`, `arch_irqs_disabled` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
