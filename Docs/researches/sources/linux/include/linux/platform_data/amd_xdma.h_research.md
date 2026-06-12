# Research: sources/linux/include/linux/platform_data/amd_xdma.h

## Purpose
Defines platform data for AMD XDMA engine channel matching and DMA slave mapping.

## Important APIs/Data Structures
`struct xdma_chan_info` stores DMA transfer direction. `XDMA_FILTER_PARAM()` casts channel info for filter callbacks. `struct xdma_platdata` contains maximum channels per direction, device map count, and `dma_slave_map` pointer.

## Control Flow
The XDMA driver consumes platform data during probe and DMAengine channel request filtering uses `xdma_chan_info` to match direction.

## Dependencies
Includes `linux/dmaengine.h` and forward-declares `struct dma_slave_map`.

## Integration Points
Links AMD XDMA platform devices with DMAengine clients and slave-map based channel lookup.

## Risks
The cast macro provides no type safety. `device_map_cnt` and `device_map` must be consistent or client channel lookup can fail or overrun.

## Test/Build Signals
Compile XDMA driver and DMAengine clients. Runtime tests should request memory-to-device and device-to-memory channels and verify slave-map matching.
