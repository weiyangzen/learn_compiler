# Research: sources/linux/arch/m68k/include/asm/m54xxgpt.h

## Purpose
Defines register addresses and bitfield helpers for the MCF54xx General Purpose Timer block.

## Important APIs/Data Structures
- Publishes per-timer register addresses `MCF_GPT_GMSx`, `MCF_GPT_GCIRx`, `MCF_GPT_GPWMx`, and `MCF_GPT_GSRx`, plus indexed forms.
- Defines field-building macros for timer mode, GPIO mode, interrupts, output compare, input capture, prescaler, PWM width, and status bits.

## Control Flow
- Declarative only; timer drivers compose register values using the macros and then write them to MMIO space.

## Dependencies
- Assumes `MCF_MBAR` is already defined by the active 54xx-family platform header.

## Integration Points
- Used by GPT/timer drivers or board code that configures PWM, GPIO, capture, or compare behavior on MCF54xx chips.

## Risks
- Field macros do not validate inputs, so out-of-range values will silently truncate.
- Because the block supports several modes, miscombined bitfields can reconfigure pins unexpectedly.

## Test/Build Signals
- Build signal is correct expansion of the helper macros in GPT driver code.
- Runtime validation should cover timer interrupts, PWM generation, and capture/compare status behavior.
