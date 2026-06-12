# Research: sources/linux/arch/mips/include/asm/sgi/pi1.h

## Purpose
This header defines the SGI PI1 parallel-port register block and the control/status bits for its DMA, interrupt, and timing behavior.

## Important APIs/Data Structures
The main structure is `struct pi1_regs`. Important fields and masks include control bits `PI1_CTRL_*`, status bits `PI1_STAT_*`, DMA control bits `PI1_DMACTRL_*`, interrupt status and mask bits `PI1_INTSTAT_*` and `PI1_INTMASK_*`, and fixed timer constants `PI1_TIME1` through `PI1_TIME4`.

## Control Flow
The header suggests a simple device-control flow: program control lines through `ctrl`, inspect printer and link status through `status`, configure DMA direction/mode and start it with `dmactrl`, manage interrupt causes via `intstat` and `intmask`, and program timing through the four timer bytes.

## Dependencies
The header is self-contained and has no includes.

## Integration Points
It is embedded within the larger IOC register block through `struct sgioc_regs`, so SGI parallel-port support and broader IOC code use it as a sub-structure rather than as a standalone MMIO block.

## Risks
The register block is compact and bit-driven, so mistakes are likely to be mode-selection or polarity issues rather than structural ones. DMA mode and FIFO-control bits look especially easy to misuse if a driver assumes PC-parallel semantics only.

## Test/Build Signals
Build signals are minimal because the file only exports structure and bit definitions. Runtime signals would include correct parallel-port control, interrupt delivery, FIFO handling, and DMA transfers when the peripheral path is exercised.
