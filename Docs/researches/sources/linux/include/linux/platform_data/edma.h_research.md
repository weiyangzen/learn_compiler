# Research: sources/linux/include/linux/platform_data/edma.h

## Purpose
This header defines TI EDMA3 platform data and resource encoding. It describes event queues, controller/channel packing, reserved channels/slots, memcpy channels, queue priorities, crossbar channels, and DMA slave maps.

## Important APIs/data structures
- `enum dma_event_q` defines event queues `EVENTQ_0` through `EVENTQ_3` and `EVENTQ_DEFAULT`.
- `EDMA_CTLR_CHAN`, `EDMA_CTLR`, and `EDMA_CHAN_SLOT` pack and unpack controller/channel identifiers; `EDMA_FILTER_PARAM` creates a DMA filter parameter array.
- `struct edma_rsv_info` points to reserved channel and slot ranges.
- `struct edma_soc_info` contains default queue, reservation data, memcpy channel list, queue-priority mapping, crossbar channels, slave map pointer, and slave count.

## Control flow
Platform code provides `edma_soc_info` to the EDMA driver. The driver reserves channels/slots, configures queue priorities, maps slave requests, and exposes available channels to DMA engine clients. Clients use packed controller/channel IDs or filter parameters to request channels.

## Dependencies
The header uses fixed-width integer types and forward-declares `struct dma_slave_map`. The filter macro relies on compound literals and integer packing conventions.

## Integration points
DaVinci/OMAP platform setup, EDMA controller registration, DMA engine slave clients, and audio/peripheral drivers integrate through queue, channel, slot, and slave-map fields.

## Risks
Packed channel identifiers must be consistently decoded. Reserved ranges and memcpy channel lists are sentinel/array based, so missing terminators or wrong ranges can expose resources owned by other cores. Queue mapping affects latency-sensitive peripherals such as audio.

## Test/build signals
Build signals include EDMA driver and clients compiling with the macros. Runtime validation should check channel reservation, slave-map lookup, memcpy channel availability, and queue assignment under concurrent DMA load.
