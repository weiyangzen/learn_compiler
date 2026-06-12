# Research: sources/linux/drivers/tee/tee_shm.c

## Purpose

This file implements generic TEE shared-memory allocation, registration, lookup, file-descriptor export, mmap, and reference-counted release. It supports pool-backed memory, dynamically registered user/kernel memory, TEE DMA-buf heap memory, and raw DMA pages when enabled.

## Important APIs/data structures

- `struct tee_shm_dma_mem` wraps DMA-page allocations when DMA-buf heaps are enabled.
- `tee_shm_alloc_user_buf()`, `tee_shm_alloc_kernel_buf()`, and `tee_shm_alloc_priv_buf()` allocate pool-backed shared memory.
- `tee_shm_register_user_buf()` and `tee_shm_register_kernel_buf()` register existing memory with provider callbacks.
- `tee_shm_register_fd()` imports a DMA-buf fd from TEE DMA heaps.
- `tee_dyn_shm_alloc_helper()` and `tee_dyn_shm_free_helper()` are reusable dynamic pool helpers.
- `tee_shm_get_fd()`, `tee_shm_get_va()`, `tee_shm_get_pa()`, `tee_shm_get_from_id()`, `tee_shm_put()`, and `tee_shm_free()` are core SHM lifetime/access APIs.

## Control flow

Pool allocation reserves an ID for user-visible buffers, allocates through the provider pool ops, installs the handle in the TEE device IDR, and returns a refcounted `tee_shm`. Dynamic registration pins/extracts pages from a user or kernel iterator, calls provider `shm_register()`, and records pages, offset, and size. DMA-buf fd registration validates the fd through `tee_heap_update_from_dma_buf()`, then installs the imported SHM in the IDR.

`tee_shm_put()` decrements the refcount under the TEE device mutex, removes IDR entries before releasing the mutex when the count reaches zero, and then calls `tee_shm_release()`. Release frees DMA pages, drops DMA-bufs, returns pool memory, or unregisters dynamic memory and unpins pages depending on flags. SHM fds use anonymous inode operations; release drops a reference and mmap remaps pool/DMA memory except user-mapped or DMA-buf-backed SHM.

## Dependencies

The file depends on TEE device/context references, provider pool ops and `shm_register`/`shm_unregister` callbacks, Linux IDR, page pinning/extraction APIs, DMA mapping helpers, anonymous inode fds, and DMA-buf heap conversion through `tee_private.h`.

## Integration points

`tee_core.c` calls allocation/registration helpers for userspace ioctls and imports SHM IDs for memref parameters. Provider drivers use `tee_shm_alloc_priv_buf()` for internal transport buffers, as QCOMTEE does. TSTEE and QCOMTEE shared-memory pools call the dynamic helper functions.

## Risks

Reference and IDR ordering is security-critical: `tee_shm_get_from_id()` assumes IDR entries never point to zero-ref objects. User registration must reject invalid addresses and unpin pages on every failure path. `tee_shm_get_va()` and `tee_shm_get_pa()` reject offsets at or beyond size, but callers must handle error returns. DMA-buf imported memory must come from the same TEE device, enforced by `tee_heap_update_from_dma_buf()`.

## Test/build signals

Runtime tests should cover `TEE_IOC_SHM_ALLOC`, `TEE_IOC_SHM_REGISTER`, `TEE_IOC_SHM_REGISTER_FD`, fd mmap/release, SHM ID lookup from memref parameters, dynamic register/unregister callbacks, and close/unregister with open SHM fds. Fault tests should cover bad IDs, out-of-bounds offsets, invalid user pointers, short page extraction, DMA-buf from another heap/device, and provider unregister failures.
