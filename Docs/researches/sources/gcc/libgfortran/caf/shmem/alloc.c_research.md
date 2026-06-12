# Research: sources/gcc/libgfortran/caf/shmem/alloc.c

## Purpose
`alloc.c` provides the coarray-aware allocation layer on top of the low-level shared-memory allocator. Its key job is to map a logical coarray identifier (`memid`) to a shared-memory block that all images can locate consistently.

## Important APIs/data structures
- `alloc_init`, `alloc_init_supervisor`
- `alloc_get_memory_by_id`, `alloc_get_memory_by_id_created`
- `alloc_free_memory_with_id`
- `alloc_get_allocator`
- Internal helper `get_memory_by_id_internal`
- Composite state `alloc`, which binds `allocator`, `hashmap`, and the shared-memory object.

## Control flow
Worker initialization connects local state to supervisor-owned shared structures, while supervisor initialization creates those structures. Allocation first prepares the shared-memory view, looks up the `memid` in the shared hashmap, and either:
1. Reuses the existing block after validating that the requested size does not exceed the stored size, or
2. Allocates a fresh block with `allocator_shared_malloc` and inserts it into the hashmap with an initial reference count.

Freeing performs the reverse: it looks up the id, decrements the hashmap refcount, and only returns the underlying block to the low-level allocator when the last reference disappears.

## Dependencies
- `alloc.h`
- `caf_error.h`
- `supervisor.h`, `shared_memory.h`, `thread_support.h`
- `hashmap.c` and `allocator.c`

## Integration points
`shmem.c` uses this layer whenever a registration class requires process-shared storage. The design lets team-local and global coarray allocations reuse one allocator while preserving stable ids.

## Risks
- Size mismatches are fatal; a reused `memid` with a different expected size indicates a logic bug elsewhere.
- Correctness depends on callers honoring the allocator lock discipline.
- The layer assumes shared-memory pointers remain stable after `shared_memory_prepare`.

## Test/build signals
- Coarray allocate/deallocate tests are the direct validation path.
- Double-free, unknown-id, and size-mismatch paths should emit deterministic runtime errors.
