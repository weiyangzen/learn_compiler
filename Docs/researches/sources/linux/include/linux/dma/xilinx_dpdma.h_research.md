# Research: sources/linux/include/linux/dma/xilinx_dpdma.h

## Purpose
This header defines the peripheral configuration payload for Xilinx DPDMA DMA engine users.

## Important APIs/data structures
- `struct xilinx_dpdma_peripheral_config` contains `video_group`, a boolean flag used by clients to describe grouped video operation to the DPDMA driver.

## Control flow
A client places this structure in `dma_slave_config.peripheral_config` and provides the matching `peripheral_size` before configuring a DMA channel. The DPDMA driver interprets the flag when preparing or configuring transfers.

## Dependencies
The file only depends on `linux/types.h` for `bool`.

## Integration points
It integrates with the generic DMA engine slave configuration path through the opaque `peripheral_config` pointer in `struct dma_slave_config`.

## Risks
Because the payload is opaque to the generic DMA core, callers and the Xilinx DPDMA driver must agree on structure size and lifetime. Missing or wrong `peripheral_size` can cause the driver to ignore or misread the flag.

## Test/build signals
Build coverage comes from DPDMA display/video clients including this header. Runtime signals are correct video group behavior after `dmaengine_slave_config()` and transfer preparation.
