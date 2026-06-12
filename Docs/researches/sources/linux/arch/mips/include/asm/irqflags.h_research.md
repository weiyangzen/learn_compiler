# Research: sources/linux/arch/mips/include/asm/irqflags.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It sits in performance-sensitive low-level paths where the header content directly shapes generated code.

## Important APIs/Data Structures
Inline helpers include `arch_local_irq_disable()`, `arch_local_irq_save()`, `arch_local_irq_restore()`, `arch_local_irq_enable()`, `arch_local_save_flags()`, `arch_irqs_disabled_flags()`, `arch_irqs_disabled()`. The macro surface is anchored by `TRACE_IRQS_RELOAD_REGS`, `TRACE_IRQS_ON`, `TRACE_IRQS_ON_RELOAD`, `TRACE_IRQS_OFF`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `arch_local_irq_disable()`, `arch_local_irq_save()`, `arch_local_irq_restore()`, `arch_local_irq_enable()`, `arch_local_save_flags()`, `arch_irqs_disabled_flags()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/compiler.h`, `linux/stringify.h`, `asm/compiler.h`, `asm/hazards.h`. Compile-time variation is controlled by `CONFIG_CPU_HAS_DIEI`, `CONFIG_CPU_LOONGSON64`, `CONFIG_CPU_LOONGSON32`, `CONFIG_IRQ_MIPS_CPU`, `CONFIG_TRACE_IRQFLAGS`, `CONFIG_64BIT`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 185 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
