# Research: sources/linux/include/linux/platform_data/dma-hsu.h

## Purpose
This header defines minimal platform data for Intel High Speed UART DMA slave selection.

## Important APIs/data structures
- `struct hsu_dma_slave` pairs a DMA device pointer with a channel ID.
- `struct device` is forward-declared for the DMA device reference.

## Control flow
A UART or platform device supplies `hsu_dma_slave` data so the DMA client can request the intended HSU DMA channel. The DMA controller/client then uses `chan_id` to bind transfers to the correct hardware channel.

## Dependencies
The header has no includes beyond its guard and relies only on the forward-declared device type.

## Integration points
Intel HSU DMA and UART platform-board code use this descriptor where firmware descriptions are not sufficient.

## Risks
The structure provides no validation range for `chan_id`; wrong IDs can bind the UART to the wrong DMA channel or fail allocation. Lifetime of `dma_dev` must outlast the client using it.

## Test/build signals
Build signals are simple inclusion by HSU DMA users. Runtime validation should confirm the requested channel is allocated and UART DMA transfers complete on the intended channel.
