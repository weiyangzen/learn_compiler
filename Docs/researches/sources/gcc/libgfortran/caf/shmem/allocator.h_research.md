# Research: sources/gcc/libgfortran/caf/shmem/allocator.h

## Purpose
`allocator.h` defines the low-level allocator contract for SHMEM shared-memory blocks. It is intentionally generic compared with `alloc.h`: this layer knows about shared-memory offsets and free lists, but not about coarray ids or team semantics.

## Important APIs/data structures
- `allocator_shared` with a shared mutex and `free_bucket_head[VOIDP_BITS]`.
- Local wrapper `allocator` containing pointers to shared state and the mapped shared-memory object.
- Public helpers `alignto`, `round_to_pagesize`, initialization routines, allocation/free entry points, and explicit lock/unlock operations.
- Global `pagesize`.

## Control flow
The exposed API implies two patterns:
- Supervisor-only one-time initialization of shared state.
- Normal worker-time allocation/free operations, optionally protected by explicit external locking for compound higher-level actions.

## Dependencies
- `shared_memory.h`
- `thread_support.h`
- `stddef.h`

## Integration points
Consumed directly by `alloc.c`, `hashmap.c`, `collective_subroutine.c`, and supervisor/sync setup. It is the main memory-management primitive for all SHMEM metadata that must live in the common mapped region.

## Risks
- The interface is low-level enough that incorrect size reuse or missing locks can corrupt shared allocator state.
- Bucket count is tied to pointer width through `VOIDP_BITS`, so portability assumptions are embedded in the data layout.

## Test/build signals
- Successful initialization is required before most of the SHMEM backend can start.
- Misuse tends to surface as later shared-structure corruption rather than immediate compile failures.
