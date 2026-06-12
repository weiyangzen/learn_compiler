# Research: sources/linux/drivers/tee/tee_private.h

## Purpose

This private header shares internal helpers and internal shared-memory wrapper state between the generic TEE core, shared-memory implementation, and DMA-heap integration.

## Important APIs/data structures

- `struct tee_shm_dmabuf_ref` embeds `struct tee_shm` for a registered DMA-buf and records offset, backing `dma_buf`, and optional parent `tee_shm`.
- `tee_shm_get_fd()` exports a TEE shared-memory handle as an anonymous file descriptor.
- `tee_shm_alloc_user_buf()` allocates user-visible shared memory from the TEE pool.
- `tee_shm_register_user_buf()` registers a userspace buffer as TEE shared memory.
- `tee_heap_update_from_dma_buf()` validates and converts TEE DMA-heap buffers into `tee_shm` data.

## Control flow

The header itself has no runtime flow. It lets `tee_core.c` call user allocation/registration helpers for ioctls, lets `tee_shm.c` expose file descriptors and consult DMA-heap metadata, and lets `tee_heap.c` provide the DMA-buf update routine.

## Dependencies

It depends on Linux cdev, completion, device, DMA-buf, kref, mutex, and type definitions. It is private to `drivers/tee` internals rather than a provider-driver public ABI.

## Integration points

`tee_core.c`, `tee_shm.c`, `tee_heap.c`, and `tee_shm_pool.c` include or interact with these declarations. Provider drivers generally use public TEE core headers instead of this private one.

## Risks

Because `struct tee_shm_dmabuf_ref` embeds `struct tee_shm`, release paths must recover the correct container based on `TEE_SHM_DMA_BUF`. The optional `parent_shm` affects reference ownership when a DMA-buf maps to a parent protected-memory object; misuse can leak or prematurely release memory.

## Test/build signals

Compile-time coverage should catch prototype drift among TEE core files. Runtime coverage comes from SHM allocation ioctls, userspace buffer registration, DMA-buf fd registration, mmap/release of SHM fds, and parent SHM behavior for protected DMA-buf heaps.
