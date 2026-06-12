# Research: sources/gcc/libgfortran/caf/shmem/supervisor.h

## Purpose
`supervisor.h` defines the central shared and local runtime state for the SHMEM backend, including image status tracking, per-process local caches, and the coarray token representation.

## Important APIs/data structures
- `image_status` enum: `IMAGE_UNKNOWN`, `IMAGE_OK`, `IMAGE_FAILED`, `IMAGE_SUCCESS`
- `image_tracker` with process identifier and status
- Shared `supervisor` object containing allocator/hashmap state, collective/sync state, active/failed counters, and the flexible array `images[]`
- Local `image` and `image_local` records
- `struct caf_shmem_token`, the main runtime token carrying `memptr`, descriptor, base address, per-image size, token id, and ownership bit
- Public functions `ensure_shmem_initialization` and `supervisor_main_loop`

## Control flow
The header defines the state machine rather than executing it. Workers and the supervisor both depend on `this_image` and `local` being populated correctly before any allocation or synchronization occurs. Token ownership fields guide deregistration paths later in `shmem.c`.

## Dependencies
- `caf/libcaf.h`
- `alloc.h`, `collective_subroutine.h`, `sync.h`
- C atomics

## Integration points
Nearly every SHMEM source file includes this header directly or indirectly. It is the main shared vocabulary for image identity, shared-state roots, and token semantics.

## Risks
- Struct layout changes have broad impact because some objects live in shared memory and others are assumed globally visible.
- `caf_shmem_token` is overloaded across several registration modes, so field interpretation depends on context.

## Test/build signals
- Initialization and registration tests validate this header’s assumptions.
- Misalignment between token semantics here and allocation logic in `shmem.c` will quickly surface as bad remote accesses or incorrect frees.
