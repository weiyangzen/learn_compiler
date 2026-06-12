# Research: sources/linux/drivers/dma-buf/dma-buf-mapping.c

## Purpose
Provides exporter-side helpers that convert arrays of physical MMIO ranges into DMA-mapped scatter-gather tables suitable for DMA-BUF attachments, including IOVA-backed and direct-bus-address paths.

## Important APIs/data structures
- `struct dma_buf_dma`: wraps `struct sg_table`, optional `struct dma_iova_state *`, and total transfer size.
- Helpers:
  - `fill_sg_entry()`
  - `calc_sg_nents()`
- Exported APIs:
  - `dma_buf_phys_vec_to_sgt()`
  - `dma_buf_free_sgt()`

## Control flow
`dma_buf_phys_vec_to_sgt()` asserts that the caller holds the DMA-BUF reservation lock, validates MMIO-only expectations, allocates per-mapping state, decides whether PCI P2PDMA can use bus addresses directly or needs host-bridge/IOMMU handling, allocates an SG table sized for either raw physical segments or a collapsed IOVA span, then iterates the physical vectors to map them. In the IOVA case it links each range into the IOVA domain and finally emits one or more SG entries covering the resulting IOVA address span.

Error paths unwind DMA mappings, IOVA state, and SG allocation carefully. On success, the helper intentionally leaves the CPU-page side of the SG entries blank and sets `orig_nents = 0` so importers can detect the DMA-only representation.

`dma_buf_free_sgt()` performs the symmetric unmap/destroy logic and frees the wrapper allocation.

## Dependencies
- `<linux/dma-buf-mapping.h>` and `<linux/dma-resv.h>`.
- PCI P2PDMA helpers, DMA API physical mapping helpers, and DMA IOVA helpers.
- Scatterlist allocation and iteration primitives.

## Integration points
- Exported in the `"DMA_BUF"` namespace for exporters handling MMIO memory.
- Depends on callers already owning a valid `struct dma_buf_attachment` and holding the associated reservation lock.
- Works with importers that consume DMA addresses only and must not inspect backing `struct page` data.

## Risks
- Intended for MMIO memory only; misuse with normal RAM-backed exporters would violate its assumptions.
- Mapping correctness depends on P2PDMA topology classification.
- The SG table is deliberately page-less; importers that illegally dereference page metadata will break.

## Test/build signals
- Build signal: always compiled as part of the DMA-BUF core.
- Debug signal: assertions and comments explicitly document the lock and importer contract.
- Functional signal: paired free routine exists and must be used for all successful mappings.
