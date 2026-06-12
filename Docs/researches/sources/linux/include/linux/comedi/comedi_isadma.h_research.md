# Research: sources/linux/include/linux/comedi/comedi_isadma.h

## Purpose
This header declares COMEDI helper support for legacy ISA DMA transfers.

## Important APIs/Data Structures
Direction constants `COMEDI_ISADMA_READ` and `COMEDI_ISADMA_WRITE` avoid depending directly on unavailable DMA mode defines. `struct comedi_isadma_desc` stores buffer virtual address, bus address, channel, sizes, and mode. `struct comedi_isadma` stores descriptors, channel numbers, current descriptor, and allocation device.

## Control Flow
When `CONFIG_ISA_DMA_API` is enabled, drivers allocate DMA descriptors, set modes, program DMA, poll or disable channels, and free resources. Without the ISA DMA API, helpers become no-ops or return 0/NULL.

## Dependencies
It depends on COMEDI device declarations, `struct device`, DMA address types, and `IS_ENABLED(CONFIG_ISA_DMA_API)`.

## Integration Points
It integrates old ISA COMEDI boards with the kernel ISA DMA API while allowing non-ISA builds to compile.

## Risks
Disabled-config stubs can hide missing hardware support. DMA mode, channel, and buffer-size mistakes can corrupt transfers. Double-buffer state in `cur_dma` must be kept consistent with hardware progress.

## Test/Build Signals
Build signals include coverage with ISA DMA enabled and disabled. Runtime signals include correct programmed transfer size, poll count, disable count, and stable acquisition under DMA load.
