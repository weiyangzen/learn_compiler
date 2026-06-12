# Research: sources/linux/arch/mips/include/asm/mach-rc32434/irq.h

## Purpose
Defines machine-specific interrupt numbering, sizing, or IRQ helper constants for this platform. These headers usually pin `NR_IRQS`, establish CPU IRQ base offsets, or publish SoC-local interrupt IDs for board and driver code.

## Important APIs/Data Structures
Representative macros/constants: `__ASM_RC32434_IRQ_H`, `NR_IRQS`, `IC_GROUP0_PEND`, `IC_GROUP0_MASK`, `IC_GROUP_OFFSET`, `NUM_INTR_GROUPS`, `GROUP0_IRQ_BASE`, `GROUP1_IRQ_BASE`, `GROUP2_IRQ_BASE`, `GROUP3_IRQ_BASE`, `GROUP4_IRQ_BASE`, `UART0_IRQ`.
Direct dependencies pulled in by the header: `asm/mach-generic/irq.h`, `asm/mach-rc32434/rb.h`.

## Control Flow
There is little or no runtime logic here. Control flow appears in interrupt controller and driver code that consumes these constants to size descriptor tables, map hardware lines, and dispatch handlers.
A critical compile-time decision in this file is the interrupt-space size published through `NR_IRQS`, which affects descriptor allocation and range validation in the generic IRQ subsystem.

## Dependencies
Depends on the generic Linux IRQ subsystem plus any included machine-local IRQ headers that provide shared constants or cascaded controller definitions.

## Integration Points
Integration points are early IRQ initialization, interrupt controller drivers, and peripheral drivers that request or acknowledge platform IRQ numbers.

## Risks
Off-by-one numbering, incorrect table sizes, or conflicting base assignments can break handler registration or route interrupts to the wrong consumer. Because many headers are minimal, their small surface area still has system-wide effect.

## Test/Build Signals
Build signal is successful compilation of machine IRQ setup code and drivers referencing the constants. Runtime signal is correct interrupt delivery, masking, and SMP affinity where the platform supports it.
