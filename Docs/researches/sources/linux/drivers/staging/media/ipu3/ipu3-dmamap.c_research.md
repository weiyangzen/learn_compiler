# Research: sources/linux/drivers/staging/media/ipu3/ipu3-dmamap.c

## Purpose

`ipu3-dmamap.c` allocates or maps memory into the IPU3 IOVA address space and records the result in `struct imgu_css_map`. It provides the CSS layer with firmware-visible DMA addresses backed either by newly allocated pages or by caller-provided scatterlists.

## Important APIs/Data Structures

- `imgu_dmamap_alloc()` allocates pages, maps them into the IPU3 MMU page tables, vmaps them into kernel virtual address space, and fills `struct imgu_css_map`.
- `imgu_dmamap_free()` reverses `imgu_dmamap_alloc()` by unmapping IOVA, `vunmap()`ing the KVA, freeing pages, and clearing `vaddr`.
- `imgu_dmamap_map_sg()` maps an existing scatterlist into a newly allocated IOVA range and fills only the DMA-address/size fields.
- `imgu_dmamap_unmap()` unmaps and frees the IOVA allocation for a map.
- `imgu_dmamap_init()` and `imgu_dmamap_exit()` manage the kernel IOVA domain/cache used by the device.
- Local helpers `imgu_dmamap_alloc_buffer()` and `imgu_dmamap_free_buffer()` allocate and free page arrays, trying higher-order pages first but splitting as needed.

## Control Flow

Allocation first reserves an IOVA range from `imgu->iova_domain`, then allocates zeroed highmem-capable pages, then maps each page into `imgu->mmu` with `imgu_mmu_map()`. After the IOVA mappings are installed, it creates a contiguous kernel mapping with `vmap()` and stores the pages, size, IOVA, and KVA in the map.

On any allocation failure, the function unwinds in reverse: free pages, unmap any already installed MMU entries, and free the IOVA range.

Scatterlist mapping validates page alignment and zero offsets, reserves an aligned IOVA range, and calls `imgu_mmu_map_sg()`. It does not create a kernel virtual address because the memory belongs to the external buffer owner.

## Dependencies

This file depends on `ipu3.h` for `struct imgu_device`, `ipu3-css-pool.h` for `struct imgu_css_map`, `ipu3-mmu.h` for IPU3 MMU operations and aperture geometry, and kernel vmalloc, page allocation, scatterlist, and IOVA APIs.

## Integration Points

`ipu3-css.c` uses `imgu_dmamap_alloc()` for firmware binaries, SP/ISP stage structures, ABI buffers, parameter blobs, and auxiliary frames. `ipu3-css-pool.c` uses the allocation/free helpers for parameter pool entries. User/video buffers can be integrated through `imgu_dmamap_map_sg()` and later released with `imgu_dmamap_unmap()`.

## Risks

`imgu_dmamap_alloc()` maps pages one by one. If a later page mapping fails, the unwind unmaps `i * PAGE_SIZE`; this depends on `i` accurately representing the number of successfully mapped pages.

The scatterlist path requires zero offsets and page-aligned lengths except for the last entry. Callers must obey those constraints or receive `-EINVAL`. Because scatterlist maps have no `vaddr`, callers must not pass them to `imgu_dmamap_free()` as if they were allocated buffers.

`imgu_dmamap_unmap()` returns early if `find_iova()` fails, leaving any caller-owned fields unchanged. Double-unmap or corrupted DMA addresses should be treated as serious ownership bugs.

## Test/Build Signals

Build coverage should include IOVA, vmalloc, and IPU3 MMU code. Runtime signals include successful CSS initialization allocations, repeated allocation/free without leaks, successful large auxiliary frame allocation/resizing, successful user buffer scatterlist mapping, and no MMU alignment errors or TLB stale-address faults during streaming.
