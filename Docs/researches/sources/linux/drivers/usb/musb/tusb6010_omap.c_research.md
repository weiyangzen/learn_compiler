# Research: sources/linux/drivers/usb/musb/tusb6010_omap.c

## Purpose
This file implements the OMAP DMA adapter for TUSB6010 when used with the MUSB core. It maps MUSB endpoint DMA requests onto DMAengine channels and TUSB DMA request lines, handling TUSB-specific sync/async FIFO windows and hardware errata.

## Important APIs/Data Structures
`struct tusb_dma_data` stores a DMA request number and `struct dma_chan`. `struct tusb_omap_dma_ch` stores per-transfer endpoint state, FIFO addressing, packet sizes, DMA address, and progress. `struct tusb_omap_dma` wraps `struct dma_controller`, the TUSB base, a fixed `dma_pool[MAX_DMAREQ]`, and a multichannel flag. Exported APIs are `tusb_dma_controller_create()` and `tusb_dma_controller_destroy()`.

## Control Flow
Creation masks DMA interrupts, clears endpoint mapping, configures burst behavior, allocates controller/channel state, requests `dmareqN` channels, and installs MUSB DMA callbacks. Channel allocation skips EP0, reuses entries from `dma_channel_pool`, assigns an endpoint, and maps either a dedicated/shared request. Programming rejects unsupported alignment/length cases, configures DMAengine, sets TX/RX CSR bits, starts the DMA descriptor, and writes TUSB endpoint transfer-size registers. Completion computes remaining bytes, handles short tail data with PIO, releases request mapping, marks the channel free, and calls `musb_dma_completion()`.

## Dependencies
The driver depends on `musb_core.h`, `tusb6010.h`, DMAengine slave APIs, platform DMA channels named `dmareq0` through `dmareq4`, and TUSB revision data from the parent MUSB device.

## Integration Points
It plugs into `tusb_ops` through `.dma_init` and `.dma_exit`. It uses MUSB endpoint registers, FIFO physical addresses, TUSB endpoint configuration registers, and the MUSB DMA controller abstraction.

## Risks
The code explicitly works around hardware issue 10, so alignment, transfer length, and sync/async window choices are fragile. `MAX_DMAREQ` is five despite comments that hardware exposes six request lines. The global `dma_channel_pool` means controller lifetime assumptions are narrow.

## Test/Build Signals
Build requires the TUSB OMAP DMA config and DMAengine support. Runtime signals include successful `dmareqN` channel requests, MUSB transfers using DMA for eligible buffers, fallback to PIO for rejected transfers, and absence of missed DMA completion interrupts.
