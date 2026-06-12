# Research: sources/gcc/libgfortran/caf/shmem/allocator.c

## Purpose
`allocator.c` implements the low-level shared-memory allocator used by the SHMEM backend. It behaves like a simplified `malloc`/`free` over shared-memory offsets, using power-of-two buckets and a shared mutex.

## Important APIs/data structures
- `allocator_init`, `allocator_init_supervisor`
- `allocator_shared_malloc`, `allocator_shared_free`
- `allocator_lock`, `allocator_unlock`
- Helpers `alignto`, `round_to_pagesize`, `next_power_of_two`
- Internal free-list node `bucket`
- Global `pagesize`

## Control flow
Initialization binds local handles to shared allocator metadata and, on the supervisor, initializes the shared mutex and empty bucket heads. Allocation rounds requests up to the next power of two, chooses a bucket index, and either pops a block from the corresponding free list or carves new space from the shared-memory region via `shared_memory_get_mem_with_alignment`. Freeing recomputes the bucket size class and pushes the block back onto the appropriate free list.

## Dependencies
- `allocator.h`
- `supervisor.h` and `thread_support.h`
- Shared-memory helpers and GCC utility macros through included headers

## Integration points
This is the substrate beneath `alloc.c`, `hashmap.c`, synchronization metadata allocation, collective buffers, and team metadata setup. Almost every shared structure in the SHMEM backend eventually comes through this allocator.

## Risks
- Freed neighboring chunks are not coalesced, as the header comment notes, so fragmentation can accumulate.
- `next_power_of_two` asserts `size != 1`; callers must not violate that assumption.
- Bucket selection uses builtin count-leading-zero operations and therefore depends on expected integer widths.

## Test/build signals
- Repeated allocate/free cycles of varying sizes are the natural stress test.
- Fragmentation and bucket reuse behavior matter more than raw correctness for long-running jobs.
