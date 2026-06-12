# Research: sources/linux/drivers/dma-buf/heaps/cma_heap.c

## Purpose
Implements a DMA-BUF heap exporter backed by the Contiguous Memory Allocator. It allocates physically contiguous pages, exports them as DMA-BUFs, manages per-device attachments, and supports mmap/vmap plus CPU cache synchronization.

## Important APIs/data structures
- `struct cma_heap`: backend registration state with heap pointer and `struct cma *`.
- `struct cma_heap_buffer`: exported-buffer state containing page array, CMA allocation handle, attachment list, lock, vmap state, and length.
- `struct dma_heap_attachment`: per-importer SG table plus mapped state.
- DMA-BUF ops:
  - attach/detach
  - map/unmap
  - begin/end CPU access
  - mmap
  - vmap/vunmap
  - release
- Heap registration path:
  - `cma_heap_allocate()`
  - `__add_cma_heap()`
  - `add_cma_heaps()`

## Control flow
Heap registration discovers the default CMA area and any indexed CMA regions, then calls `dma_heap_add()` for each. Allocation page-aligns the request, allocates a contiguous CMA block, zeroes it, builds a page-pointer array, fills a DMA-BUF export descriptor, and exports the buffer.

Importer attachment builds an SG table over the backing pages, links it into the buffer's attachment list, and stores attachment-private state. Map/unmap calls `dma_map_sgtable()` / `dma_unmap_sgtable()` on that table. CPU access hooks invalidate or flush any shared kernel vmap and synchronize all currently mapped attachments for CPU or device access.

Userspace `mmap` installs a fault handler that inserts PFNs lazily from the page array. Kernel `vmap` is cached with a reference count. Release warns on leaked kernel maps, frees the page array, returns the contiguous region to CMA, and frees the buffer object.

## Dependencies
- CMA APIs, DMA-BUF core/heap APIs, scatterlists, VM helpers, and page/cache helpers.
- The generic heap framework via `dma_heap_add()`.

## Integration points
- Registers one heap device per discovered CMA area, including `default_cma_region`.
- Produces standard DMA-BUFs consumed through the generic `dma_buf` APIs.
- Uses the common heap framework's `dma_heap_get_name()` and `dma_heap_get_drvdata()`.

## Risks
- Allocation success depends on contiguous memory availability and CMA alignment constraints.
- Mapping state is tracked per attachment; stale importer behavior can cause synchronization surprises.
- The release path warns if a kernel vmap is still active, indicating consumer misuse.

## Test/build signals
- Build signal: compiled only with `CONFIG_DMABUF_HEAPS_CMA`.
- Runtime signal: successful module init should register CMA heap device nodes for available regions.
- Functional signal: exported buffers support mmap faulting and per-attachment DMA mapping.
