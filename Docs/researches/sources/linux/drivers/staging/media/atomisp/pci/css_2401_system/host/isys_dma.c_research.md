# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma.c

## Purpose
Provides ISP2401 input-system DMA channel limits and a helper to program maximum burst size.

## Important APIs/Data Structures
Defines `N_ISYS2401_DMA_CHANNEL_PROCS` and implements `isys2401_dma_set_max_burst_size()`.

## Control Flow
The burst-size helper asserts DMA id and 1..255 size, then writes `max_burst_size - 1` to the DMA device-info register for DDR connection.

## Dependencies
Depends on `system_local.h`, `isys_dma_global.h`, `assert_support.h`, and `isys_dma_private.h`.

## Integration Points
Used by input-system DMA setup before moving data from IBUF to DDR/VMEM.

## Risks
Only one DMA id/channel table entry is defined here. Burst size is range-checked by assertions; bad values in non-assert builds may program invalid hardware values.

## Test/Build Signals
Build confirms DMA macros and private store helper. Runtime signals include stable DMA transfers and expected register writes in hardware traces.
