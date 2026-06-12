# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.c

## Purpose
This file implements a simple page-backed dma-buf exporter for GEM selftests. It lets import tests exercise dma-buf paths without depending on an external driver.

## Important APIs/Data Structures
The static `mock_dmabuf_ops` supplies `map_dma_buf`, `unmap_dma_buf`, `release`, `mmap`, `vmap`, and `vunmap` callbacks. `mock_dmabuf()` allocates `struct mock_dmabuf` plus pages and exports them through `dma_buf_export()`. Mapping helpers create an sg table and call `dma_map_sgtable()`, while vmap uses `vm_map_ram()`.

## Control Flow
Creation allocates the flexible mock structure, allocates each page, fills `DEFINE_DMA_BUF_EXPORT_INFO`, and exports. Attachment mapping builds an sg table from the stored pages and DMA maps it for the attachment device. Unmap reverses DMA and sg allocations. Release drops all page references and frees the mock object. mmap is intentionally unsupported with `-ENODEV`.

## Dependencies
The file depends on Linux dma-buf, scatterlist, DMA mapping, vmalloc/vmap helpers, page allocation, and the `mock_dmabuf.h` structure/to_mock helper.

## Integration Points
It integrates with `i915_gem_dmabuf.c` import tests by presenting a foreign dma-buf with basic map and vmap support.

## Risks
The mock exporter is intentionally minimal: mmap is unsupported and pages are simple single-page sg entries. It should not be treated as a full external-driver model. Error paths must release any pages allocated before failure.

## Test/Build Signals
Build signals are successful dma-buf ops compilation. Runtime pass signals are successful mock dma-buf creation, successful attachment mapping/vmap in import tests, and clean page release when the dma-buf reference is dropped.
