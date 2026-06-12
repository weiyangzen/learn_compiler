# Research: sources/linux/include/linux/platform_data/amd_qdma.h

## Purpose
Defines platform data for AMD QDMA engine channel matching, IRQ indexing, DMA device linkage, and slave-map registration.

## Important APIs/Data Structures
`struct qdma_queue_info` stores `enum dma_transfer_direction dir` for queue filtering. `QDMA_FILTER_PARAM()` casts queue info for DMAengine filter use. `struct qdma_platdata` provides maximum memory-mapped channels per direction, first IRQ index, a `dma_slave_map`, and the device used for DMA operations.

## Control Flow
Platform setup passes `qdma_platdata` to the QDMA driver. DMA channel requests can use the filter parameter to match transfer direction.

## Dependencies
Includes `linux/dmaengine.h`; forward-declares `struct dma_slave_map` and uses `struct device`.

## Integration Points
Connects AMD QDMA platform devices to DMAengine channel discovery, IRQ resources, slave mapping, and DMA-capable device context.

## Risks
Wrong `irq_index` or `max_mm_channels` can misalign channel allocation and interrupt handling. The filter macro is an unchecked cast, so callers must pass a valid `struct qdma_queue_info`.

## Test/Build Signals
Build QDMA with DMAengine users. Runtime validation should request channels in both directions and verify IRQ routing and DMA mapping device behavior.
