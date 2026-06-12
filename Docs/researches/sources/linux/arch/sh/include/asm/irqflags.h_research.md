# Research: sources/linux/arch/sh/include/asm/irqflags.h

## Purpose
Implements SH interrupt enable/disable and save/restore flag primitives around the status register.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_IRQFLAGS_H`, `ARCH_IRQ_DISABLED`, `ARCH_IRQ_ENABLED`.
- Direct include dependencies visible in the file are `<asm-generic/irqflags.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm-generic/irqflags.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- IRQ controller code and low-level entry paths depend on these constants or helpers to route and acknowledge interrupts correctly.

## Risks
- IRQ flag or controller bugs can lose interrupts, wedge the system in masked state, or recurse unexpectedly in entry code.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_IRQFLAGS_H`, `ARCH_IRQ_DISABLED`, `ARCH_IRQ_ENABLED` without falling back to generic definitions.
- File shape signal: this header is 10 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
