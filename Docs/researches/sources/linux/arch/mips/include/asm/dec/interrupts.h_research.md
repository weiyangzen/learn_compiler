# Research: sources/linux/arch/mips/include/asm/dec/interrupts.h

## Purpose
Miscellaneous definitions used to initialise the interrupt vector table

## Important APIs/Data Structures
Key structs/enums/typedefs: i.
Important macros/constants: __ASM_DEC_INTERRUPTS_H, DEC_IRQ_CASCADE, DEC_IRQ_AB_RECV, DEC_IRQ_AB_XMIT, DEC_IRQ_DZ11, DEC_IRQ_ASC, DEC_IRQ_FLOPPY, DEC_IRQ_FPU, DEC_IRQ_HALT, DEC_IRQ_ISDN, DEC_IRQ_LANCE, DEC_IRQ_BUS.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_DEC_INTERRUPTS_H, DEC_IRQ_CASCADE, DEC_IRQ_AB_RECV, DEC_IRQ_AB_XMIT, DEC_IRQ_DZ11, DEC_IRQ_ASC, DEC_IRQ_FLOPPY, DEC_IRQ_FPU.

## Dependencies
Direct includes: irq.h, asm/mipsregs.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
