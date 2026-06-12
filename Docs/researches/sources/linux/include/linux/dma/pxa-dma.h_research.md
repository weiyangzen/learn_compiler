# Research: sources/linux/include/linux/dma/pxa-dma.h

## Purpose
This header defines PXA DMA channel priority and filter parameters for DMA engine clients on PXA platforms.

## Important APIs/Data Structures
`enum pxad_chan_prio` defines high, normal, and low priority channel classes. `struct pxad_param` stores a DMA request line and priority.

## Control Flow
Peripheral drivers provide `pxad_param` while requesting or filtering DMA channels. The PXA DMA driver uses the request line and priority to select and configure a channel.

## Dependencies
It depends on the PXA DMA engine implementation and DMA channel filtering conventions.

## Integration Points
This is the small platform contract between PXA peripheral drivers and the PXA DMA controller driver.

## Risks
Wrong request-line numbers bind a peripheral to the wrong DMA source. Priority overuse can starve normal or low-priority channels.

## Test/Build Signals
Signals include PXA client builds, DMA channel allocation with each priority, and peripheral transfer tests using the configured request line.
