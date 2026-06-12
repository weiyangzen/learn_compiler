# Research: sources/linux/drivers/tee/amdtee/shm_pool.c

## Purpose
`shm_pool.c` implements the AMD-TEE shared-memory pool used by the TEE core. It allocates zeroed page-backed buffers, translates them for the PSP, and maps each allocation into the AMD TEE before exposing it as `struct tee_shm`.

## Important APIs/Data Structures
The important API is `amdtee_config_shm()`, which returns a `struct tee_shm_pool` with `pool_ops`. The pool callbacks are `pool_op_alloc()`, `pool_op_free()`, and `pool_op_destroy_pool()`.

## Control Flow
Allocation computes a page order, allocates zeroed pages, fills `shm->kaddr`, `shm->paddr`, and rounded `shm->size`, then calls `amdtee_map_shmem()` to obtain a secure-world buffer mapping. Freeing calls `amdtee_unmap_shmem()` and releases the original pages. Destroying the pool frees the pool descriptor.

## Dependencies
It depends on `__get_free_pages()`, `free_pages()`, PSP physical address translation via `__psp_pa()`, the TEE shared-memory pool API, and AMD-TEE map/unmap helpers from `core.c`.

## Integration Points
`core.c` calls `amdtee_config_shm()` during module initialization and passes the resulting pool to `tee_device_alloc()`. Allocated buffers are later referenced by AMD parameter conversion through context-local buffer IDs.

## Risks
The callback ignores alignments larger than page alignment. Allocation failure after secure mapping must unmap/free in the right order. Since `amdtee_map_shmem()` uses the TEE context attached to `shm`, this pool assumes valid context state is present for allocations that need secure mapping.

## Test/Build Signals
Build signals are compatibility with `struct tee_shm_pool_ops`. Runtime signals include page-aligned, zeroed allocations; successful PSP mapping on allocation; unmap before free; and no stale entries in the AMD context shared-memory list after TEE buffers are released.
