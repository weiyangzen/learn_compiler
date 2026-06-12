# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.c

## Purpose
This file implements a write-combined DMA command-buffer suballocator for Etnaviv. It provides small command-buffer allocations from a 512 KiB coherent DMA region and maps that region into GPU IOMMU contexts.

## Important APIs/Data Structures
APIs are `etnaviv_cmdbuf_suballoc_new`, `etnaviv_cmdbuf_suballoc_destroy`, `etnaviv_cmdbuf_suballoc_map`, `etnaviv_cmdbuf_suballoc_unmap`, `etnaviv_cmdbuf_init`, `etnaviv_cmdbuf_free`, `etnaviv_cmdbuf_get_va`, and `etnaviv_cmdbuf_get_pa`. The private `struct etnaviv_cmdbuf_suballoc` stores device, CPU virtual address, DMA address, allocation bitmap, mutex, free-space flag, and wait queue. Allocation granularity is 4 KiB within a 512 KiB pool.

## Control Flow
Suballocator creation allocates metadata and a write-combined DMA buffer. Mapping delegates to the IOMMU layer to expose the whole suballocation pool in a context. `etnaviv_cmdbuf_init` computes a power-of-two bitmap order for the requested size, tries to reserve free granules, waits up to ten seconds for free space when full, then assigns `suballoc_offset` and CPU `vaddr`. Free releases the bitmap region, marks free space, and wakes waiters. VA/PA helpers add the suballocation offset to the mapping or DMA base.

## Dependencies
The file depends on Linux DMA mapping APIs, mutexes, bitmaps, wait queues, and local Etnaviv IOMMU/GEM/GPU definitions. It assumes `ETNAVIV_SOFTPIN_START_ADDRESS` is at least the suballocation size.

## Integration Points
The DRM bind path creates one suballocator for command buffers. Per-file MMU contexts map it, submit paths allocate command buffers from it, and ring/flop-reset code converts offsets to GPU or physical addresses.

## Risks
The bitmap allocation uses power-of-two regions, which can waste space and cause fragmentation under varied command sizes. A full pool can block submit allocation for up to ten seconds and return `-ETIMEDOUT`. Lifetime must ensure command buffers are not freed while GPU execution still references them.

## Test/Build Signals
Build signals include DMA and IOMMU helper linkage. Runtime signals include successful suballocator creation during driver bind, no timeout waiting for command-buffer space under normal submit load, correct GPU VA from `etnaviv_cmdbuf_get_va`, and wakeups after `etnaviv_cmdbuf_free`.
