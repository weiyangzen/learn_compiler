# Research: sources/linux/kernel/dma/remap.c

## Purpose
`remap.c` implements common vmalloc-area remapping helpers for coherent DMA memory. It lets DMA code create and free kernel virtual mappings with DMA-coherent page protections.

## Important APIs/Data Structures
- `dma_common_find_pages()` returns the page array for a `VM_DMA_COHERENT` vmalloc area.
- `dma_common_pages_remap()` vmaps an existing array of pages with `VM_DMA_COHERENT` and records the page array in the `vm_struct`.
- `dma_common_contiguous_remap()` builds a temporary page array for a contiguous page range and vmaps it.
- `dma_common_free_remap()` validates and unmaps a coherent remap.

## Control Flow
The find helper looks up the vmalloc metadata for a CPU address and only accepts areas flagged as DMA coherent. Page-array remapping calls `vmap()` and, on success, stores the caller-provided page list in the `vm_struct`. Contiguous remapping allocates a temporary page-pointer array, fills it by walking from the first page, vmaps the range, and frees the temporary array. Freeing looks up the vmalloc area, warns if it is not a coherent DMA mapping, and calls `vunmap()`.

## Dependencies
- Vmalloc metadata and mapping APIs: `find_vm_area()`, `vmap()`, and `vunmap()`.
- Page-array allocation helpers `kvmalloc_objs()` and `kvfree()`.
- DMA mapping declarations from `linux/dma-map-ops.h`.

## Integration Points
- Used by DMA coherent allocation code that needs a non-cacheable or otherwise special kernel mapping.
- `pool.c` calls `dma_common_contiguous_remap()` for atomic DMA pool memory under `CONFIG_DMA_DIRECT_REMAP`.
- Other DMA helpers can use `dma_common_find_pages()` to recover page arrays for coherent vmalloc mappings.

## Risks
- The helpers rely on `VM_DMA_COHERENT` as a guard; freeing or inspecting an unrelated vmalloc area triggers warnings and is rejected.
- `dma_common_pages_remap()` stores the caller-owned page array in `vm_struct`, so lifetime expectations must be clear.
- These helpers cannot be used from non-sleeping contexts because `vmap()` and allocation can sleep.
- Incorrect page protections can break coherency or cacheability assumptions.

## Test/Build Signals
- Build coverage comes from DMA remap configurations that compile these common helpers.
- Runtime signals include successful vmap/vunmap of coherent pages and warnings on invalid frees.
- Tests should cover both array-backed and contiguous remaps, failure to allocate the temporary page array, and rejection of non-`VM_DMA_COHERENT` addresses.
