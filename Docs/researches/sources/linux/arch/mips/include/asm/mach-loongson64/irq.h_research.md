# Research: sources/linux/arch/mips/include/asm/mach-loongson64/irq.h

## Purpose
Defines machine-specific interrupt numbering, sizing, or IRQ helper constants for this platform. These headers usually pin `NR_IRQS`, establish CPU IRQ base offsets, or publish SoC-local interrupt IDs for board and driver code.

## Important APIs/Data Structures
Representative macros/constants: `__ASM_MACH_LOONGSON64_IRQ_H_`, `NR_IRQS_LEGACY`, `NR_MIPS_CPU_IRQS`, `NR_MAX_CHAINED_IRQS`, `NR_IRQS`, `MAX_IO_PICS`, `MIPS_CPU_IRQ_BASE`, `GSI_MIN_CPU_IRQ`.
Direct dependencies pulled in by the header: `asm/mach-generic/irq.h`.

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
