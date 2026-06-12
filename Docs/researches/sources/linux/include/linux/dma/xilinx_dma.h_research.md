# Research: sources/linux/include/linux/dma/xilinx_dma.h

## Purpose
This header exposes a small Xilinx VDMA configuration contract on top of the generic DMA engine API.

## Important APIs/data structures
- `struct xilinx_vdma_config` carries frame delay, gen-lock, master sync, frame count, park mode, interrupt coalescing, delay, reset, external frame sync, and vertical-flip settings.
- `xilinx_vdma_channel_set_config()` applies that configuration to a `struct dma_chan`.

## Control flow
A client obtains a DMA channel through the DMA engine API, fills `struct xilinx_vdma_config`, and calls `xilinx_vdma_channel_set_config()` before or while programming VDMA transfers. The actual validation and hardware programming live in the implementation outside this header.

## Dependencies
The header depends on `linux/dma-mapping.h` and `linux/dmaengine.h` for DMA address/channel types and generic DMA abstractions.

## Integration points
It bridges Xilinx-specific video DMA channel controls with generic `struct dma_chan` users. Video display/capture drivers can keep generic DMA submission while still passing VDMA-specific mode configuration.

## Risks
Most fields are plain integers with no type-level range enforcement. Incorrect frame numbers, reset sequencing, coalescing, or external sync settings must be caught by the implementation or hardware.

## Test/build signals
Compile success requires the Xilinx DMA driver implementation to export `xilinx_vdma_channel_set_config()`. Runtime validation is visible through stable VDMA frame movement, correct parking/sync behavior, and absence of DMA engine errors after configuration.
