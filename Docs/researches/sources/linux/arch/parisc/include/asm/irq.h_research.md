# Research: sources/linux/arch/parisc/include/asm/irq.h

## Purpose
Declares PARISC IRQ numbering limits and the architecture IRQ initialization surface.

## Important APIs/Data Structures
Named structures: `struct irq_chip`, `struct irq_data`. Defined inline/local routines: `irq_canonicalize`. Important macros/constants: `NO_IRQ`, `GSC_IRQ_BASE`, `GSC_IRQ_MAX`, `CPU_IRQ_BASE`, `TIMER_IRQ`, `IPI_IRQ`, `CPU_IRQ_MAX`, `NR_IRQS`.

## Control Flow
Mostly static constants plus declarations; runtime flow is in the platform IRQ code that consumes these values.

## Dependencies
Direct include dependencies: `linux/cpumask.h`, `asm/types.h`. Behavior/layout depends on config guards such as `CONFIG_GSC`.

## Integration Points
Included by generic IRQ code, platform setup, and PARISC interrupt controllers.

## Risks
Incorrect IRQ limits or declarations can truncate controller support or cause bad descriptor allocation.

## Test/Build Signals
Signals are successful interrupt controller init and working device interrupts across the supported platform set.
