# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma_private.h

## Purpose
Implements private ISP2401 input-system DMA register load/store helpers.

## Important APIs/Data Structures
Provides `isys2401_dma_reg_store()` and `isys2401_dma_reg_load()`. Uses DMA id base-address arrays and `hrt_data` register values.

## Control Flow
Each helper asserts a valid DMA id and base address, computes `base + reg * sizeof(hrt_data)`, then calls `ia_css_device_store_uint32()` or `ia_css_device_load_uint32()`.

## Dependencies
Depends on `isys_dma_public.h`, `device_access.h`, `assert_support.h`, `dma.h`, `dma_v2_defs.h`, and `print_support.h`.

## Integration Points
Used by `isys_dma.c` and other DMA configuration routines to access memory-mapped input-system DMA registers.

## Risks
Function bodies live in a header; inclusion/linkage model must avoid duplicate external definitions unless controlled elsewhere. Address calculation assumes 32-bit register stride.

## Test/Build Signals
Build catches missing base arrays and register macros. Runtime validation is correct DMA register read/write logging and functional input DMA.
