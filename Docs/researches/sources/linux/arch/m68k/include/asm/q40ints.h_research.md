# Research: sources/linux/arch/m68k/include/asm/q40ints.h

## Purpose
Defines m68k architecture-specific constants, types, and inline helpers.

## Important APIs/Data Structures
- Constants/macros: `Q40_IRQ_MAX`, `Q40_IRQ_SAMPLE`, `Q40_IRQ_KEYBOARD`, `Q40_IRQ_FRAME`, `Q40_IRQ_KEYB_MASK`, `Q40_IRQ_SER_MASK`, `Q40_IRQ_FRAME_MASK`, `Q40_IRQ_EXT_MASK`, `Q40_IRQ3_MASK`, `Q40_IRQ4_MASK`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
