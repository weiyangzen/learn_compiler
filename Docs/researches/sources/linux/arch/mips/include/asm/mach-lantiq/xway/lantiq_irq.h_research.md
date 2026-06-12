# Research: sources/linux/arch/mips/include/asm/mach-lantiq/xway/lantiq_irq.h

## Purpose
Defines machine-specific interrupt numbering, sizing, or IRQ helper constants for this platform. These headers usually pin `NR_IRQS`, establish CPU IRQ base offsets, or publish SoC-local interrupt IDs for board and driver code.

## Important APIs/Data Structures
Representative macros/constants: `_LANTIQ_XWAY_IRQ_H__`, `INT_NUM_IRQ0`, `INT_NUM_IM0_IRL0`, `INT_NUM_IM1_IRL0`, `INT_NUM_IM2_IRL0`, `INT_NUM_IM3_IRL0`, `INT_NUM_IM4_IRL0`, `INT_NUM_IM_OFFSET`, `LTQ_DMA_CH0_INT`, `MAX_IM`.

## Control Flow
There is little or no runtime logic here. Control flow appears in interrupt controller and driver code that consumes these constants to size descriptor tables, map hardware lines, and dispatch handlers.

## Dependencies
Depends on the generic Linux IRQ subsystem plus any included machine-local IRQ headers that provide shared constants or cascaded controller definitions.

## Integration Points
Integration points are early IRQ initialization, interrupt controller drivers, and peripheral drivers that request or acknowledge platform IRQ numbers.

## Risks
Off-by-one numbering, incorrect table sizes, or conflicting base assignments can break handler registration or route interrupts to the wrong consumer. Because many headers are minimal, their small surface area still has system-wide effect.

## Test/Build Signals
Build signal is successful compilation of machine IRQ setup code and drivers referencing the constants. Runtime signal is correct interrupt delivery, masking, and SMP affinity where the platform supports it.
