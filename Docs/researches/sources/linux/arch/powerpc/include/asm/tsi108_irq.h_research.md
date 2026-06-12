# Research: sources/linux/arch/powerpc/include/asm/tsi108_irq.h

## Purpose
Interrupt-vector numbering and routing constants for the Tsi108 interrupt controller and PCI demux. The header comment frames it as Alex Bounine, <alexandreb at tundra.com) See file CREDITS for list of people who contributed to this project.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_TSI108_IRQ_H`, `TSI108_IRQ_REG_BASE`, `TSI108_IRQ`, `TSI108_MAX_VECTORS`, `MAX_TASK_PRIO`, `TSI108_IRQ_SPURIOUS`, `DEFAULT_PRIO_LVL`, `IRQ_TSI108_EXT_INT0`.

## Control Flow
This header is primarily declarative, so it influences control flow by constraining how callers encode state, choose architecture branches, and sequence follow-on low-level operations.

## Dependencies


## Integration Points
The header integrates through the architecture subsystems that include it for constants, inline helpers, or ABI layout rather than through a standalone implementation file.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
