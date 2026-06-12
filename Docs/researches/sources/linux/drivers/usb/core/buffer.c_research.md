# Research: sources/linux/drivers/usb/core/buffer.c

## Purpose
This file implements USB host-controller DMA buffer allocation helpers used by core HCD code and URB paths. It provides small coherent DMA pools, local-memory pool support, PIO fallbacks, and page-sized DMA mapping helpers for usbfs mmap.

## Important APIs and Data Structures
Public functions are `usb_init_pool_max()`, `hcd_buffer_create()`, `hcd_buffer_destroy()`, `hcd_buffer_alloc()`, `hcd_buffer_free()`, `hcd_buffer_alloc_pages()`, and `hcd_buffer_free_pages()`. It uses `struct usb_hcd`, `struct usb_bus`, HCD DMA capability helpers, `hcd->pool[]`, `hcd->localmem_pool`, and static `pool_max[]` sizes.

## Control Flow
Initialization adjusts the smallest pool for `ARCH_DMA_MINALIGN`. HCD setup calls `hcd_buffer_create()` to create DMA pools unless the controller uses local memory or no DMA. Allocation first handles zero size, then local memory, then PIO kmalloc, then the smallest fitting DMA pool, and finally `dma_alloc_coherent()`. Freeing mirrors the same selection using the allocation size. Page helpers use local memory with page alignment, raw pages for PIO, or coherent DMA for DMA-capable controllers.

## Dependencies
The file depends on DMA mapping APIs, DMA pools, genalloc pools, page allocation, USB HCD structures, and architecture DMA alignment constraints.

## Integration Points
USB HCD setup/teardown calls create/destroy, while core transfer allocation and usbfs mmap paths use the alloc/free helpers through the USB bus. The helpers abstract controller DMA behavior from higher-level USB code.

## Risks
Freeing must use the same size used for allocation so the correct pool is selected. `ARCH_DMA_MINALIGN` above 128 triggers a build-time failure in this implementation. Local-memory and PIO paths return different DMA sentinel values, so callers must treat `DMA_MAPPING_ERROR` and all-ones DMA addresses correctly. Pool tuning is static and may be inefficient for unusual workloads.

## Test and Build Signals
Build signals include DMA, genalloc, and HCD APIs resolving under USB core builds. Runtime signals include successful HCD pool creation, no DMA mapping warnings, correct usbfs mmap behavior, and clean HCD teardown without DMA pool leaks.
