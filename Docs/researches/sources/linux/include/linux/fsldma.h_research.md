# Research: sources/linux/include/linux/fsldma.h

## Purpose
`fsldma.h` declares a minimal Freescale DMA helper for externally starting or stopping a DMA channel.

## Important APIs/Data Structures
The sole API is `fsl_dma_external_start(struct dma_chan *dchan, int enable)`, where `enable` selects whether external start is active.

## Control Flow
DMA users call the helper with a DMA engine channel and desired enable state; the implementation configures the channel's external start behavior.

## Dependencies
It references `struct dma_chan`, normally supplied by DMA engine headers included by users.

## Integration Points
Freescale DMA engine drivers and peripherals that require externally triggered DMA transfers use this declaration.

## Risks
The header intentionally exposes no capability check; callers must ensure the channel is a compatible Freescale DMA channel. Enabling external start on the wrong channel could fail or misconfigure transfer triggering.

## Test/Build Signals
Build coverage from DMA users and runtime tests for external trigger enable/disable, transfer start, and invalid-channel handling validate the interface.
