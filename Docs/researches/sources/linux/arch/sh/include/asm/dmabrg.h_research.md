# Research: sources/linux/arch/sh/include/asm/dmabrg.h

## Purpose
Provides DMA bridge register definitions and helper prototypes for SH bridge-assisted DMA routing.

## Important APIs/Data Structures
- Primary callable routines include `dmabrg_free_irq`.
- Important macros and constants include `_DMABRG_H_`, `DMABRGIRQ_USBDMA`, `DMABRGIRQ_USBDMAERR`, `DMABRGIRQ_A0TXF`, `DMABRGIRQ_A0TXH`, `DMABRGIRQ_A0RXF`, `DMABRGIRQ_A0RXH`, `DMABRGIRQ_A1TXF`, ....

## Control Flow
- The file's executable flow is concentrated in `dmabrg_free_irq`, which are the main entry points other SH code reaches.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Cross-file linkage is visible through extern declarations like `dmabrg_free_irq`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- DMA descriptor or register mistakes can corrupt memory, hang peripherals, or require device-specific timing to reproduce.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `dmabrg_free_irq`.
- File shape signal: this header is 24 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
