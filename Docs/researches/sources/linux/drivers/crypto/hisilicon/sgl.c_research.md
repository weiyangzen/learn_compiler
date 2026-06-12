# Research: sources/linux/drivers/crypto/hisilicon/sgl.c

## Purpose
This file provides a reusable hardware scatter-gather list allocator and mapper for HiSilicon accelerator drivers. It creates coherent pools of hardware SGL descriptors, maps Linux `scatterlist` chains into those descriptors, and unmaps/clears them after accelerator requests complete.

## Important APIs/Data Structures
- `hisi_acc_create_sgl_pool()` allocates a pool of aligned `struct hisi_acc_hw_sgl` objects backed by up to five coherent DMA blocks.
- `hisi_acc_free_sgl_pool()` releases the coherent blocks and pool wrapper.
- `hisi_acc_sg_buf_map_to_hw_sgl()` maps one Linux scatterlist into one hardware SGL entry from the pool and returns both CPU and DMA addresses for that descriptor.
- `hisi_acc_sg_buf_unmap()` undoes the DMA mapping, clears the populated SGE entries, and resets header counters.
- `struct hisi_acc_hw_sgl` is the hardware-visible SGL header with a flexible array of `struct acc_hw_sge` entries.
- `struct hisi_acc_sgl_pool` tracks block geometry, per-block DMA bases, total count, SGE count, and object size for indexed lookup.

## Control Flow
- Pool creation computes the aligned SGL object size, determines how many fit into a maximal DMA block, allocates full and remainder blocks, and stores sizing metadata.
- Request-time mapping uses `acc_get_sgl()` to convert a pool index into a CPU pointer and DMA address, then `dma_map_sg()` maps the source scatterlist.
- `sg_map_to_hw_sg()` copies each mapped SG entry into the hardware descriptor, `inc_hw_sgl_sge()` increments the live SGE count, and `update_hw_sgl_sum_sge()` stores the fixed SGL capacity.
- Unmapping walks the populated SGE count, clears cached pointers and lengths, resets the SGL counters, and calls `dma_unmap_sg()` on the original scatterlist.

## Dependencies
- Depends on Linux DMA API, scatterlist helpers, slab allocation, and alignment helpers.
- Exported APIs are consumed by multiple HiSilicon accelerator drivers; from the listed sources, `sec_crypto.c` and `zip_crypto.c` are direct clients.
- Assumes the hardware wants a preallocated, coherent, fixed-capacity SGL structure rather than driver-built transient descriptor memory.

## Integration Points
- `sec_crypto.c` uses the pool for SEC source and destination SG traffic when pbuf mode is not used.
- `zip_crypto.c` uses one pool per compress/decompress queue context, allocating two SGL objects per logical request for source and destination.
- The exported symbols make this file a shared utility layer rather than a device-specific implementation.

## Risks
- The implementation only supports a single hardware SGL per request; if a scatterlist maps to more entries than the pool’s configured `sge_nr`, the request is rejected.
- Pool sizing is bounded by `HISI_ACC_MEM_BLOCK_NR`; large counts or small `sgl_size` combinations can fail pool creation.
- Correctness depends on callers using distinct indices per in-flight request. Reusing a live index would corrupt DMA-visible descriptors.
- The unmap path assumes the original scatterlist still exists and corresponds to the mapped descriptor.

## Test/Build Signals
- Build signals are the exported GPL symbols and successful linkage into HiSilicon accelerator drivers.
- Runtime success signals include successful DMA mapping, non-NULL coherent pool creation, and request completion without “Fail to allocate hw SG buffer” or “DMA mapping for SG error” logs.
- Runtime failure signals include oversize scatterlists, coherent allocation failures, and map/unmap imbalance visible as IOMMU or DMA errors in client drivers.

