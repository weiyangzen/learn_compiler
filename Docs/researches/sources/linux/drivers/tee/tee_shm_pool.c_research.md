# Research: sources/linux/drivers/tee/tee_shm_pool.c

## Purpose

This file implements a generic reserved-memory TEE shared-memory pool backed by `gen_pool`. It is used by TEE providers that have a fixed contiguous shared-memory carveout instead of dynamically allocated registered memory.

## Important APIs/data structures

- `pool_op_gen_alloc()` allocates aligned zeroed chunks from the gen_pool and fills `tee_shm` virtual address, physical address, size, and flags.
- `pool_op_gen_free()` returns a chunk to the gen_pool.
- `pool_op_gen_destroy_pool()` destroys the gen_pool and frees the pool wrapper.
- `tee_shm_pool_alloc_res_mem()` creates a `tee_shm_pool` from virtual address, physical address, size, and minimum allocation order.

## Control flow

Pool creation validates page alignment for virtual address, physical address, and size, allocates a pool wrapper, creates a gen_pool, adds the reserved memory as a virtual-to-physical range, attaches generic pool ops, and returns the pool. Allocation rounds size to the requested/minimum alignment, uses first-fit aligned allocation, zeroes the allocation, records the physical address via `gen_pool_virt_to_phys()`, and clears `TEE_SHM_DYNAMIC` because static pool chunks do not need per-allocation secure-world registration.

## Dependencies

The file depends on Linux gen_pool, DMA-buf includes through TEE internals, and public TEE core shared-memory types. It is independent of any specific TEE provider.

## Integration points

TEE provider drivers can pass the returned pool to `tee_device_alloc()`. `tee_shm.c` invokes the pool ops through generic allocation helpers when a provider uses a reserved-memory pool.

## Risks

The API assumes the caller supplies valid, mapped, page-aligned reserved memory. Misconfigured physical/virtual ranges would expose wrong memory to secure world. Allocation alignment is at least the gen_pool minimum order; callers requiring stricter hardware alignment must pass it explicitly. The pool frees by virtual address and recorded size, so corrupted `tee_shm` metadata would affect the allocator.

## Test/build signals

Build coverage comes from `CONFIG_TEE`. Runtime tests should create a reserved pool, allocate/free SHM of several sizes and alignments, verify zeroed memory and physical address translation, reject unaligned inputs, and destroy the pool with no outstanding allocations.
