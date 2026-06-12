# Research: sources/linux/kernel/dma/coherent.c

## Purpose
`coherent.c` manages reserved coherent DMA memory pools. It supports per-device coherent memory declared by platform code or device tree, optional global coherent memory, allocation/free/mmap helpers for those pools, and reserved-memory bindings for `shared-dma-pool`.

## Important APIs and Data Structures
- `struct dma_coherent_mem` stores the remapped virtual base, device DMA base, PFN base, page count, allocation bitmap, spinlock, and DMA offset policy.
- `dma_declare_coherent_memory()` attaches a reserved coherent region to a device.
- `dma_release_coherent_memory()` releases a device coherent pool.
- `dma_alloc_from_dev_coherent()`, `dma_release_from_dev_coherent()`, and `dma_mmap_from_dev_coherent()` let generic/arch DMA allocation paths consume per-device pools.
- Under `CONFIG_DMA_GLOBAL_POOL`, global helpers allocate, release, mmap, and initialize a default coherent area.
- `rmem_dma_ops` binds device-tree reserved memory to devices.

## Control Flow
Pool initialization remaps the physical range with `memremap(..., MEMREMAP_WC)`, allocates a bitmap sized by pages, and records address translation state. Allocation locks the bitmap, finds a free region by order, computes the DMA handle, unlocks, zeroes memory, and returns the virtual pointer. Release and mmap first verify that the virtual address lies inside the pool, then release bitmap bits or map PFNs into userspace.

For device tree reserved memory, node setup rejects reusable regions and ARM regions without `no-map`, records linux default coherent pool data when configured, and later initializes or reuses the `dma_coherent_mem` in `rmem_dma_device_init()`.

## Dependencies
The file depends on memremap/memunmap, bitmaps, spinlocks, DMA address translation helpers, vm remapping, device-tree reserved-memory APIs, and optional global-pool config.

## Integration Points
`dma_direct_mmap()` checks per-device and global coherent pools before falling back to direct PFN remap. Non-coherent direct allocations can use the global pool when configured. Device tree `shared-dma-pool` regions with coherent semantics call into this file through reserved-memory ops.

## Risks
Only one coherent pool may be assigned to a device; duplicate assignment returns `-EBUSY` but `rmem_dma_device_init()` does not propagate that return in this version. Bitmap allocation is order-based, so fragmentation can cause allocation failure. Reserved memory outside a device's DMA mask only warns, so drivers may still receive unusable addresses. Pool lifetime is shared with reserved-memory state, so freeing a per-device reference must not destroy a pool still owned by reserved memory.

## Test/Build Signals
Build coverage requires `CONFIG_DMA_DECLARE_COHERENT`, with global paths under `CONFIG_DMA_GLOBAL_POOL` and DT paths under `CONFIG_OF_RESERVED_MEM`. Runtime signals include reserved-memory boot messages, successful `dma_alloc_coherent()` from per-device/global pools, mmap of coherent buffers, warnings for DMA-mask mismatches, and clean release behavior.
