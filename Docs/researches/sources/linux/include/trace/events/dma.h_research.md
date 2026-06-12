# Research: sources/linux/include/trace/events/dma.h

## Purpose
This header defines the `dma` trace system for DMA mapping, unmapping, allocation, free, scatter-gather, and cache-synchronization operations. It gives driver and architecture DMA paths a uniform way to record physical addresses, DMA addresses, sizes, directions, allocation flags, and DMA attributes.

## Important APIs/data structures
The public trace contracts use `struct device`, `phys_addr_t`, `dma_addr_t`, `enum dma_data_direction`, `gfp_t`, `struct sg_table`, and `struct scatterlist`. Helper printers expose `DMA_BIDIRECTIONAL`, `DMA_TO_DEVICE`, `DMA_FROM_DEVICE`, `DMA_NONE`, and `DMA_ATTR_*` names. Event classes generate `dma_map_phys`, `dma_unmap_phys`, `dma_alloc`, `dma_alloc_pages`, `dma_alloc_sgt_err`, `dma_free`, `dma_free_pages`, `dma_sync_single_for_cpu`, `dma_sync_single_for_device`, `dma_sync_sg_for_cpu`, and `dma_sync_sg_for_device`. Standalone events include `dma_alloc_sgt`, `dma_free_sgt`, `dma_map_sg`, `dma_map_sg_err`, and `dma_unmap_sg`.

## Control flow
Each tracepoint snapshots the device name and relevant address ranges during `TP_fast_assign`. Scatter-gather events iterate with `for_each_sg()` to copy physical addresses, DMA addresses, and lengths into dynamic arrays. `dma_map_sg` limits stored SG entries to `DMA_TRACE_MAX_ENTRIES` (128) and sets a `truncated` field when the original list is larger.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<linux/dma-direction.h>`, `<linux/dma-mapping.h>`, and `<trace/events/mmflags.h>`. It uses `dev_name()`, `show_gfp_flags()`, `sg_phys()`, `sg_dma_address()`, `sg_dma_len()`, `min_t()`, and trace array printers.

## Integration points
DMA API implementations can call these tracepoints around map/unmap/allocation/free/sync operations. They connect device-driver behavior to IOMMU, SWIOTLB, coherent allocation, page allocation, and cache-maintenance diagnosis.

## Risks
Tracing can expose physical and DMA addresses and can be expensive for large SG lists, though the main map event has a 128-entry cap. The error event `dma_map_sg_err` stores all `nents` physical addresses without the same cap. Callers must pass live SG tables and devices until assignment completes.

## Test/build signals
Build signals are compiler coverage of DMA tracepoint users and all referenced attribute constants. Runtime signals include enabling `dma:*` events while running driver DMA mapping, coherent allocation, SG mapping, and sync workloads. Tests should include large SG lists to confirm truncation output and normal/error paths.
