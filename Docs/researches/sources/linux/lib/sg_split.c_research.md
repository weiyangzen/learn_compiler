# Research: sources/linux/lib/sg_split.c

## Purpose
`sg_split.c` splits an input scatterlist into multiple newly allocated output scatterlists representing contiguous byte ranges after an initial skip. It supports both unmapped physical SG metadata and already-DMA-mapped metadata.

## Important APIs/Data Structures
- `struct sg_splitter` stores the first input SG entry for a split, number of entries, first-entry skip, last-entry length, and output SG pointer.
- `sg_calculate_split()` computes how each requested split maps onto the input list.
- `sg_split_phys()` copies physical SG entries and adjusts offsets/lengths.
- `sg_split_mapped()` copies DMA address/length metadata for mapped input.
- `sg_split()` is the exported allocator and orchestration API.

## Control Flow
`sg_split()` allocates an array of split descriptors, calculates physical split boundaries over `sg_nents(in)`, allocates each output list to the computed entry count, then copies physical entries. If `in_mapped_nents` is non-zero, it recalculates boundaries using DMA lengths and patches DMA fields into the outputs. On error it frees all allocated outputs and returns the error.

## Dependencies
The file depends on `linux/scatterlist.h`, slab allocation, `sg_nents()`, `sg_next()`, `sg_dma_len()`, `sg_dma_address()`, and SG end-marker helpers.

## Integration Points
Callers that split DMA buffers into protocol or device-sized pieces can use this instead of building new SG tables manually. The caller owns the returned output arrays and must free each with `kfree()`.

## Risks
Physical length and DMA-mapped length can diverge after DMA mapping; the second calculation is required and can fail independently. The output lists are shallow copies of input page references, so ownership of underlying pages is unchanged. Boundary logic is sensitive when a split starts and ends inside the same input entry.

## Test/Build Signals
Useful tests should cover splits at SG boundaries, splits inside entries, non-zero `skip`, mapped versus unmapped lists, and allocation failure cleanup. No direct test module appears in this subset.
