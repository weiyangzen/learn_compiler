# Research: sources/linux/arch/sh/include/asm/hardirq.h

## Purpose
Defines SH hardirq bookkeeping, including the interrupt-stack pointer declarations used by irqentry code.

## Important APIs/Data Structures
- Primary callable routines include `ack_bad_irq`.
- Important macros and constants include `__ASM_SH_HARDIRQ_H`, `ack_bad_irq`, `ARCH_WANTS_NMI_IRQSTAT`.
- Direct include dependencies visible in the file are `<asm-generic/hardirq.h>`.

## Control Flow
- The file's executable flow is concentrated in `ack_bad_irq`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm-generic/hardirq.h>`.
- Cross-file linkage is visible through extern declarations like `ack_bad_irq`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- IRQ controller code and low-level entry paths depend on these constants or helpers to route and acknowledge interrupts correctly.

## Risks
- IRQ flag or controller bugs can lose interrupts, wedge the system in masked state, or recurse unexpectedly in entry code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `ack_bad_irq`.
- File shape signal: this header is 11 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
