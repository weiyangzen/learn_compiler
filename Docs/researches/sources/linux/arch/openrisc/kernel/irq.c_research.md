# Research: sources/linux/arch/openrisc/kernel/irq.c

## Purpose
Provides the small OpenRISC IRQ-local wrapper layer that exposes interrupt flag save/restore helpers and initializes the irqchip hierarchy.

## Important APIs/Data Structures
- functions: `arch_local_save_flags`, `arch_local_irq_restore`, `init_IRQ`
- declarations: `EXPORT_SYMBOL`

## Control Flow
The runtime path is small: it snapshots or restores the processor interrupt-enable state and delegates global interrupt topology setup to the generic irqchip initialization flow.

## Dependencies
- Direct includes: `linux/interrupt.h`, `linux/init.h`, `linux/ftrace.h`, `linux/irq.h`, `linux/irqchip.h`, `linux/export.h`, `linux/irqflags.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `arch_local_save_flags`, `arch_local_irq_restore`, `init_IRQ`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
