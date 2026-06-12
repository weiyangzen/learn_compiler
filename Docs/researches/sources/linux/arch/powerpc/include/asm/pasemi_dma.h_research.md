# Research: sources/linux/arch/powerpc/include/asm/pasemi_dma.h

## Purpose
Defines the register map, descriptor/status formats, channel types, and service APIs for the PA Semi on-chip DMA engine used by networking, function, and security drivers.

## Important APIs/data structures
- `struct pasdma_status` describes aggregated RX/TX status memory.
- Large register/mask sets `PAS_DMA_*` and `PAS_IOB_*` cover capability discovery, common control, RX/TX interface rings, per-channel configuration, counters, timeouts, and interrupt causes.
- `enum pasemi_dmachan_type` and `struct pasemi_dmachan` describe channel identity and state.
- Extern APIs such as `pasemi_dma_alloc_chan()`, `pasemi_dma_start_chan()`, `pasemi_dma_alloc_ring()`, and register read/write helpers form the operational interface.

## Control flow
Drivers discover hardware capabilities from config-space registers, allocate a channel, allocate/setup rings, program register fields with these masks, start the engine, and later stop/free the channel and rings.

## Dependencies
This header is mostly self-contained, but its APIs assume PCI config access and DMA-capable backing memory provided elsewhere.

## Integration points
Consumed by PA Semi DMA clients, especially Ethernet and accelerator drivers that need raw register definitions and channel-management helpers.

## Risks
The surface area is large and hardware-specific. Ring-base sizing, descriptor-count fields, and interrupt/status masks must match hardware exactly or DMA corruption is likely.

## Test/build signals
Signals include PA Semi driver builds and runtime bring-up of RX/TX channels, ring allocation, start/stop flows, and interrupt/status handling.
