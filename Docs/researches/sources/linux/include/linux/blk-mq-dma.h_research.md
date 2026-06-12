# Research: sources/linux/include/linux/blk-mq-dma.h

## Purpose
`blk-mq-dma.h` defines DMA mapping iteration helpers for block multi-queue requests. It lets drivers walk request payloads as DMA address ranges, including PCI peer-to-peer mappings and IOVA coalescing state.

## Important APIs/Data Structures
- `struct blk_map_iter`: internal bio/bvec iterator state plus an `is_integrity` flag.
- `struct blk_dma_iter`: public per-iteration output containing DMA address, length, P2PDMA map state, failure status, and internal iterator state.
- Iteration API: `blk_rq_dma_map_iter_start()` and `blk_rq_dma_map_iter_next()`.
- Coalescing/unmap helpers: `blk_rq_dma_map_coalesce()` and `blk_rq_dma_unmap()`.

## Control Flow
Callers start mapping a request with `blk_rq_dma_map_iter_start()`, then repeatedly consume address/length ranges through `blk_rq_dma_map_iter_next()`. If mapping fails, the iterator's `status` is valid. `blk_rq_dma_map_coalesce()` checks whether IOVA mapping collapsed the request into one range. `blk_rq_dma_unmap()` skips unmap work for bus-address P2PDMA mappings, destroys IOVA mappings when used, and otherwise tells callers whether manual segment unmap is still needed.

## Dependencies
The header includes `linux/blk-mq.h` and `linux/pci-p2pdma.h`. It depends on DMA mapping APIs such as `dma_use_iova()`, `dma_iova_destroy()`, `dma_need_unmap()`, `rq_dma_dir()`, `struct dma_iova_state`, and `enum pci_p2pdma_map_type`.

## Integration Points
Block drivers use this API when turning a `struct request` into hardware DMA descriptors. `blk-integrity.h` mirrors the same style for integrity payload DMA iteration. `blk-mq.h` supplies request structure, direction helpers, and segment counts.

## Risks
Drivers must unmap exactly what was mapped, respecting P2PDMA map type and IOVA state. Ignoring `iter.status` after a false return can convert mapping failures into I/O corruption. Coalesced mappings change descriptor assumptions, so hardware descriptor setup must handle both single-range and per-segment paths.

## Test/Build Signals
Build with PCI P2PDMA and DMA IOVA support combinations. Runtime signals include successful high-segment-count I/O, P2PDMA traffic where available, no DMA API debug warnings, and correct cleanup on partial mapping failure.
