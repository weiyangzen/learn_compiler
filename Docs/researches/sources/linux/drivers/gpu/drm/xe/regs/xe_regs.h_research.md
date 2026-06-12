# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_regs.h

## Purpose
This header collects general Xe top-level, SoC, memory, stolen-memory, FLR, and PCI/GGTT-related register definitions shared by multiple driver areas.

## Important APIs/Data Structures
It defines `SOC_BASE`, control registers such as `GU_CNTL_PROTECTED`, `GU_CNTL`, `GU_DEBUG`, `VIRTUAL_CTRL_REG`, tile/config registers like `XEHP_MTCFG_ADDR`, graphics memory control registers `GGC`, `DSMBASE`, `GSMBASE`, `STOLEN_RESERVED`, and PCI remap/LMEM related macros. Associated bit fields include FLR bits, LMEM init, tile count, GMS/GGMS, BDSM, and WOPCM size masks.

## Control Flow
No functions are present. Initialization and low-level device code read/write these registers during discovery, reset/FLR, stolen memory setup, LMEM setup, and virtualization setup.

## Dependencies
It includes `regs/xe_reg_defs.h`.

## Integration Points
The file is a base dependency for SoC-relative headers and device initialization paths that need global control, stolen memory, GGTT, or tile configuration registers.

## Risks
These are early-boot and reset-sensitive registers. Incorrect masks can mis-detect tile count, memory aperture, WOPCM size, or FLR state, causing broader device initialization failures.

## Test/Build Signals
Build coverage is broad because many register headers include this file. Runtime signals include successful PCI/device probe, memory discovery, tile count detection, and FLR handling.
