# Research: sources/linux/arch/sh/include/asm/dma-register.h

## Purpose
Declares DMAC register offsets and bit definitions shared by the SH DMA engine support code.

## Important APIs/Data Structures
- Important macros and constants include `DMA_REGISTER_H`, `SAR`, `DAR`, `TCR`, `CHCR`, `DMAOR`, `DMAOR_AE`, `DMAOR_NMIF`, ....

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- DMA descriptor or register mistakes can corrupt memory, hang peripherals, or require device-specific timing to reproduce.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `DMA_REGISTER_H`, `SAR`, `DAR`, `TCR`, `CHCR`, `DMAOR`, ... without falling back to generic definitions.
- File shape signal: this header is 50 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
