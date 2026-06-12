# Research: sources/linux/block/blk-mq-dma.c

## Purpose
This file maps blk-mq requests into DMA segments or scatterlists. It provides iterator-style DMA mapping for payload and integrity data, including support for direct DMA, IOVA-based DMA aggregation, and PCI peer-to-peer mappings.

## Important APIs/Data Structures
The main exported APIs are `blk_rq_dma_map_iter_start()`, `blk_rq_dma_map_iter_next()`, `__blk_rq_map_sg()`, `blk_rq_integrity_dma_map_iter_start()`, `blk_rq_integrity_dma_map_iter_next()`, and `blk_rq_map_integrity_sg()`. Internal state revolves around `struct blk_map_iter`, `struct blk_dma_iter`, `struct phys_vec`, and optional `struct dma_iova_state`. The iterators abstract over regular bio vectors, special payloads, chained bios, and integrity vectors.

## Control Flow
Mapping begins by initializing a `blk_map_iter` from the request, then `blk_map_iter_next()` walks bio vectors while coalescing physically mergeable adjacent ranges up to queue segment-size limits. `blk_dma_map_iter_start()` inspects the first physical segment to choose between PCI P2P bus-address mapping, ordinary direct DMA mapping, or an IOVA-based path that can aggregate multiple segments into one DMA mapping if the request and device boundaries allow it. Subsequent calls to `blk_rq_dma_map_iter_next()` or the integrity equivalents continue the mapping one segment at a time. Scatterlist builders reuse the same iterator logic to fill SG entries and verify the resulting segment count against the request’s precomputed physical or integrity segment limits.

## Dependencies
The code depends on blk-mq queue limits, DMA mapping APIs, `dma_iova_*` helpers, PCI P2P DMA helpers, scatterlist primitives, and optional integrity metadata support. It assumes request segment counts were computed consistently with the same physical-merge rules used here.

## Integration Points
This file sits between blk-mq requests and low-level drivers. Drivers can either iterate DMA mappings directly through the iterator APIs or ask the block layer to populate a scatterlist. The integrity helpers mirror the payload path so protection-information capable drivers can map both streams consistently.

## Risks
The IOVA path is more complex because it spans allocation, repeated linking, sync, and teardown on failure, so error propagation through `iter->status` must remain exact. P2P support adds another behavioral split: bus-address mappings bypass normal DMA APIs, while host-bridge P2P is treated like ordinary DMA with an MMIO attribute. Subtle divergence between segment counting in the merge layer and segment construction here would surface as SG overruns or WARN/BUG conditions.

## Test/Build Signals
Build signals are successful export of the DMA and integrity mapping helpers and clean linkage against DMA, PCI P2P, and scatterlist APIs. Runtime signals include correct single- or multi-segment DMA iteration, working IOVA aggregation on supported devices, successful SG population bounded by `rq->nr_phys_segments`, and correct integrity SG sizing for integrity-enabled queues.
