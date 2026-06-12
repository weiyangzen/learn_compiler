# Research: sources/linux/include/linux/platform_data/dma-dw.h

## Purpose
This header defines platform data for Synopsys DesignWare DMA controllers and their slave peripherals. It describes controller capacity, arbitration preferences, bus-master widths, burst limits, protection bits, and platform quirks.

## Important APIs/data structures
- `struct dw_dma_slave` identifies a DMA master device, source/destination request lines, memory/peripheral masters, an allowed-channel mask, and handshake polarity.
- `struct dw_dma_platform_data` provides number of AHB masters/channels, channel allocation order, priority direction, block size, per-master data widths, per-channel multi-block and max-burst values, protection-control bits, and quirks.
- Constants define maximum masters/channels, burst range, allocation/priority modes, protection masks, and `DW_DMA_QUIRK_XBAR_PRESENT`.

## Control flow
Platform setup describes the controller once through `dw_dma_platform_data`; slave users describe per-device request-line constraints through `dw_dma_slave`. The DMA driver uses those values during probe and channel allocation to choose channels, priorities, bus masters, and hardware transfer limits.

## Dependencies
The header depends on Linux bit helpers and fixed-width types. It forward-declares `struct device` so slave descriptors can reference DMA master devices without pulling in full device headers.

## Integration points
DesignWare DMA controller drivers consume controller pdata. Peripheral drivers pass or match `dw_dma_slave` data when requesting DMA channels for platform-board configurations that are not fully described by firmware nodes.

## Risks
Out-of-range channel/master counts, wrong data widths, or incorrect request-line IDs can break transfers or starve channels. A zero `channels` mask means any channel, so accidental zeroing broadens allocation. Handshake polarity and crossbar quirks must match the SoC integration.

## Test/build signals
Compile-time signals are type availability and constant use by DesignWare DMA code. Runtime signals include successful probe with expected channel count, DMA slave channel allocation, and transfer tests that respect burst/block limits.
