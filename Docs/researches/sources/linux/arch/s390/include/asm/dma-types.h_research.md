# Research: sources/linux/arch/s390/include/asm/dma-types.h

## Purpose
Defines s390 DMA-related type and address abstractions. It is consumed by I/O headers that need stable DMA field sizes and annotations.

## Important APIs/Data Structures
- `__va()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_DMA_TYPES_H_`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/io.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__va`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_DMA_TYPES_H_`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
