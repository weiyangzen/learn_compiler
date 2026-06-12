# Research: sources/linux/drivers/tee/tee_heap.c

## Purpose

This file implements optional TEE-backed DMA heaps and protected-memory static pools. It lets TEE providers expose protected memory as DMA-buf heaps and lets registered DMA-bufs be converted back into TEE shared-memory objects when used by the same TEE device.

## Important APIs/data structures

- `struct tee_dma_heap` tracks one global DMA heap ID, owning TEE device, protected-memory pool, kref, and shutdown state.
- `struct tee_heap_buffer` is the DMA-buf private data holding heap, size, offset, and scatter-gather table.
- `struct tee_heap_attachment` stores per-device mapped SG-table copies.
- `tee_device_register_dma_heap()` binds a TEE device and protected-memory pool to a heap ID.
- `tee_device_put_all_dma_heaps()` detaches all heaps owned by a TEE device during unregister.
- `tee_heap_update_from_dma_buf()` validates a TEE heap DMA-buf and fills a `tee_shm`.
- `tee_protmem_static_pool_alloc()` creates a protected-memory pool from a static physical range.

## Control flow

When DMA-buf heap support is enabled, `tee_device_register_dma_heap()` either reuses an existing heap entry or allocates a new `dma_heap`, attaches the TEE device and pool, and takes a TEE device reference. Heap allocation takes a heap reference under lock, allocates protected memory through `pool->ops->alloc()`, exports a DMA-buf with custom ops, and releases the heap reference when the DMA-buf is freed. Attach/map operations copy and DMA-map the SG table per attachment.

When a TEE provider unregisters, `tee_device_put_all_dma_heaps()` marks matching heaps shutting down and drops the registration reference. The heap release callback destroys the protected-memory pool and drops the TEE device reference after all outstanding buffers release. The static protected-memory pool uses a gen_pool over a page-aligned physical range and supplies one-entry SG tables.

## Dependencies

The file depends on DMA-buf, DMA heap, scatterlist, xarray, gen_pool, TEE device references, and `struct tee_protmem_pool_ops`. If `CONFIG_TEE_DMABUF_HEAPS` is disabled, the DMA-heap APIs compile as `-EINVAL` or no-op stubs while static protected pools remain available.

## Integration points

`tee_shm_register_fd()` in `tee_shm.c` calls `tee_heap_update_from_dma_buf()` for DMA-buf fd registration. TEE providers can register heaps with `tee_device_register_dma_heap()` and can create static pools with `tee_protmem_static_pool_alloc()`. `tee_device_unregister()` calls `tee_device_put_all_dma_heaps()`.

## Risks

The global xarray reserves one heap per ID, so duplicate registrations must handle busy and reuse states correctly. Heap lifetime relies on mutex-protected krefs and `shutting_down`; stale DMA-bufs can outlive provider unregister and must not access freed device state. `tee_heap_update_from_dma_buf()` only accepts DMA-bufs from this file's ops and same TEE device, which is important for security. Static pools require page-aligned valid physical memory.

## Test/build signals

Build with and without `CONFIG_TEE_DMABUF_HEAPS` should cover both real and stub paths. Runtime tests should register each supported heap ID, allocate DMA-bufs, attach/map/unmap them, register the fd as TEE SHM, and unregister the TEE device while buffers remain open. Static pool tests should validate allocation, free, update_shm physical address calculation, and rejection of unaligned or invalid ranges.
