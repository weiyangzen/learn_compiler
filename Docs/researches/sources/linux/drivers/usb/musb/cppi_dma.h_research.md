# Research: sources/linux/drivers/usb/musb/cppi_dma.h

## Purpose
This header defines CPPI and CPPI41 DMA data structures used by MUSB DMA implementations. It covers older CPPI state RAM and descriptor formats plus the per-channel state used by the CPPI41 DMA engine implementation.

## Important APIs and Data Structures
Important structures are `struct cppi_tx_stateram`, `struct cppi_rx_stateram`, `struct cppi_descriptor`, `struct cppi_channel`, `struct cppi`, and `struct cppi41_dma_channel`. Descriptor flags include `CPPI_SOP_SET`, `CPPI_EOP_SET`, `CPPI_OWN_SET`, `CPPI_EOQ_MASK`, `CPPI_ZERO_SET`, and `CPPI_RXABT_MASK`. `CPPI_DESCRIPTOR_ALIGN` fixes descriptor alignment at 16 bytes.

## Control Flow
The header has no executable control flow. It describes the memory layout that DMA code uses while allocating channels, preparing descriptors, tracking current transfer buffers, and reporting completion through the generic `struct dma_channel` embedded in CPPI-specific channel structures.

## Dependencies
It includes list, errno, slab, DMA pool, DMA engine, `musb_core.h`, and `musb_dma.h`. The CPPI41 channel structure depends on DMA engine cookies and channels and on `struct musb_hw_ep` from the MUSB core.

## Integration Points
`musb_cppi41.c` consumes `struct cppi41_dma_channel` and the common DMA abstraction. DA8xx and DSPS glue can select CPPI41 via their platform ops. The older CPPI structures are available to CPPI implementations that share MUSB's DMA controller interface.

## Risks
These structures are hardware-facing, so field order, alignment, and bit definitions must match CPPI expectations. The header mixes CPPI generations, which can make it easy to apply old descriptor assumptions to CPPI41 DMA engine state. The `private_data` relationship between `struct dma_channel` and CPPI channel wrappers must remain consistent.

## Test and Build Signals
Build signals include CPPI41 sources compiling with this header and DMA engine types available. Runtime signals include channel allocation with valid `struct dma_channel.private_data`, correctly aligned descriptors for older CPPI paths, and successful CPPI41 transfer accounting through `transferred`, `prog_len`, and `cookie`.
