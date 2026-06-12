# Research: sources/gcc/libgfortran/caf/shmem/alloc.h

## Purpose
`alloc.h` defines the high-level shared-memory allocation interface used by the SHMEM coarray runtime. It wraps a generic bucket allocator and a `memid` hashmap into a coarray-specific service that can associate logical allocations across images.

## Important APIs/data structures
- Shared part `alloc_shared` containing `allocator_shared`.
- Local per-image state `alloc` with fields `as`, `mem`, `alloc`, and `hm`.
- Public functions for initialization, lookup-or-create allocation by id, freeing by id, and exposing the underlying allocator.

## Control flow
The header declares a split model:
- The supervisor creates and initializes the shared allocator state once.
- Each worker binds to that shared state and uses the same API for later allocations.
- Lookup-by-id functions may either return an existing block or create a new one, which is the core synchronization pattern for coarray registration.

## Dependencies
- `allocator.h`
- `hashmap.h`

## Integration points
Included by `sync.h`, `collective_subroutine.h`, `teams_mgmt.h`, and `supervisor.h`, so it sits near the center of the SHMEM support graph. `shmem.c` depends on this API for most registration and team metadata storage.

## Risks
- The type name `alloc` contains a field also named `alloc`, which is legal but easy to misread.
- Locking expectations are partly encoded in comments rather than types.
- Because the API exposes the underlying allocator pointer, higher layers can bypass the safer `memid` mapping when needed.

## Test/build signals
- Build-time signal is mostly structural: many SHMEM modules include this header.
- Runtime validation depends on consistent cross-image allocation ids and correct free semantics under load.
