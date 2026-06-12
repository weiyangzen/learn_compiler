# Research: sources/linux/include/linux/platform_data/dma-mcf-edma.h

## Purpose
This header defines platform data for Freescale ColdFire eDMA engines. It describes the number of DMA channels and maps slave devices to DMA requests.

## Important APIs/data structures
- `mcf_edma_filter_fn(struct dma_chan *chan, void *param)` is declared as the DMA channel filter callback.
- `MCF_EDMA_FILTER_PARAM(ch)` casts a channel number into the filter parameter form.
- `struct mcf_edma_platform_data` contains `dma_channels`, a `dma_slave_map` array pointer, and the slave-map entry count.

## Control flow
Platform setup supplies channel count and slave mapping. DMA clients use the filter parameter macro and filter callback to select a channel, while the controller driver registers the mapped slave channels with the DMA engine core.

## Dependencies
The header forward-declares `struct dma_slave_map` and references `struct dma_chan` in the filter declaration. The including implementation must provide the DMA engine type declarations.

## Integration points
ColdFire platform code, eDMA controller driver, and DMA slave clients meet through the platform-data structure and filter callback.

## Risks
Casting channel IDs through `void *` is not type-safe and depends on consistent interpretation by the filter function. Wrong `slavecnt` or stale `slave_map` entries can expose invalid request lines.

## Test/build signals
Build signals include successful linkage of `mcf_edma_filter_fn`. Runtime checks should confirm the advertised channel count, slave-map matching, and successful DMA transfers for mapped peripherals.
