# Research: sources/linux/include/linux/dma-buf-mapping.h

## Purpose
This header declares helpers for representing physical-vector DMA-buf mappings as scatter-gather tables.

## Important APIs/Data Structures
`dma_buf_phys_vec_to_sgt()` builds an `sg_table` for a `struct dma_buf_attachment` from an array of `struct dma_vec` entries and a count. `dma_buf_free_sgt()` frees the table for a given attachment, direction, and optional skip-sync behavior.

## Control Flow
An exporter or mapping helper converts physical vectors into an sg table for DMA mapping, hands it to the importer, and later frees it with the same attachment and DMA direction.

## Dependencies
It depends on dma-buf attachment objects, scatter-gather tables, DMA directions, and `struct dma_vec` definitions supplied by included DMA mapping infrastructure.

## Integration Points
The helper is a bridge between lower-level physical segment descriptions and the sg-table contract expected by dma-buf importers.

## Risks
The vector count, segment lengths, and direction must match the actual buffer mapping. Skip-sync behavior must be used only when cache ownership is already correct.

## Test/Build Signals
Signals include build coverage for exporters using physical vectors, sg-table creation failure paths, map/unmap symmetry, and DMA API debug warnings for wrong sync or direction.
