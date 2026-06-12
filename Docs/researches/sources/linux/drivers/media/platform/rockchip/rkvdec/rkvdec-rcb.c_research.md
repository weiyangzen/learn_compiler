# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.c

## Purpose

This file implements the row/column buffer manager used by newer Rockchip RKVDEC variants. It sizes per-frame RCB scratch buffers from the negotiated decoded frame dimensions, prefers SRAM-backed storage when a device-tree SRAM pool is available, falls back to coherent DMA memory, and exposes the resulting DMA addresses and sizes to codec register programming code.

## Important APIs/Data Structures

- `struct rkvdec_rcb_config` owns the per-context RCB array and the number of successfully allocated buffers.
- `rkvdec_allocate_rcb()` allocates all buffers described by a `struct rcb_size_info` table.
- `rkvdec_free_rcb()` releases SRAM, IOMMU mappings, DMA buffers, and the config object.
- `rkvdec_rcb_buf_dma_addr()`, `rkvdec_rcb_buf_size()`, and `rkvdec_rcb_buf_count()` are the accessors used by codec backends.
- `struct rkvdec_aux_buf` and `enum rkvdec_alloc_type` from `rkvdec.h` record CPU address, device address, size, and allocation class.

## Control Flow

`rkvdec_allocate_rcb()` returns early when a variant has no RCB size table. Otherwise it allocates a config object, sizes each RCB as multiplier times decoded width or height, and tries `gen_pool_dma_zalloc_align()` from `dev->sram_pool`. If an IOMMU domain exists, SRAM physical addresses are mapped into the domain and the register-facing DMA address is replaced with the IOMMU address. Failed SRAM mapping falls through to coherent DMA allocation. On any allocation failure the function calls `rkvdec_free_rcb()` to clean up partial state.

## Dependencies

This file depends on the RKVDEC context/device definitions, `rkvdec-rcb.h` size descriptors, Linux generic pools for SRAM, DMA coherent allocation, optional IOMMU mapping, and decoded format dimensions already negotiated by the V4L2 core path.

## Integration Points

`rkvdec_start_streaming()` in `rkvdec.c` invokes this allocator before codec `start()`. VDPU381 and VDPU383 H.264/HEVC backends iterate `rkvdec_rcb_buf_count()` and program the returned addresses into common address registers. `rkvdec_stop_streaming()` frees the buffers after codec teardown.

## Risks

The allocator assumes `ctx->decoded_fmt` is final when output streaming starts; a stale width or height would under-size scratch storage. SRAM plus IOMMU mapping uses the SRAM virtual address as the IOVA, so unmap/free sizes must stay aligned exactly with allocation sizes. Accessors do not validate `ctx->rcb_config` or `id`, so callers must only use them for variants that successfully allocated RCBs.

## Test/Build Signals

Build coverage comes from compiling the RKVDEC driver with VDPU381 or VDPU383 support. Runtime signals include successful stream-on on RK3588/RK3576-class devices, no "No sram node" fallback surprises when SRAM is expected, no IOMMU faults from RCB accesses, and clean stream-off without DMA or gen_pool leak reports.
