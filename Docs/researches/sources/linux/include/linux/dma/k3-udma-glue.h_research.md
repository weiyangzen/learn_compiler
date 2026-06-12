# Research: sources/linux/include/linux/dma/k3-udma-glue.h

## Purpose
This header declares TI K3 UDMA glue APIs that provide higher-level transmit and receive channel management for packet-oriented drivers.

## Important APIs/Data Structures
TX configuration is represented by `struct k3_udma_glue_tx_channel_cfg`; RX uses `struct k3_udma_glue_rx_flow_cfg` and `struct k3_udma_glue_rx_channel_cfg`. Opaque TX/RX channel handles are requested and released through `k3_udma_glue_request_*_chn()` and release helpers. APIs enable/disable channels, push and pop descriptors, tear down/reset channels, query descriptor sizes, queue IDs, IRQs, flow IDs, and convert DMA to CPPI5 addresses.

## Control Flow
A driver requests a TX or RX channel with configuration, initializes flows for RX, enables the channel, pushes descriptors, handles IRQs by popping completions, and tears down/resets before release.

## Dependencies
It depends on TI K3 UDMA, CPPI5 descriptors, DMA addresses, IRQ routing, and device-managed platform data.

## Integration Points
Network and packet peripheral drivers use this glue instead of programming UDMA rings and flows directly.

## Risks
Descriptor size, flow IDs, teardown direction, and address conversion must match firmware and hardware expectations. RX flow enable/disable must be paired with channel state.

## Test/Build Signals
Signals include TX/RX channel request, descriptor push/pop, IRQ retrieval, flow initialization, teardown/reset, and packet loopback or network transfer tests on K3 hardware.
