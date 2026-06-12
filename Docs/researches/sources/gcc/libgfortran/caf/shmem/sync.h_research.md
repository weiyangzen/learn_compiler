# Research: sources/gcc/libgfortran/caf/shmem/sync.h

## Purpose
`sync.h` declares the SHMEM backend’s synchronization state and APIs for image-table sync, team barriers, and event/lock support.

## Important APIs/data structures
- Shared state `sync_shared` containing:
  - `event_lock`
  - `event_cond`
  - `sync_images_table_lock`
  - shared-memory pointers to the sync matrix and trigger condition variables
- Local state `sync_t` with cached table and trigger pointers
- `caf_shmem_lock_t` alias and `event_t` typedef
- Public initialization and synchronization functions

## Control flow
The interface separates one-time supervisor allocation/initialization from worker-side attachment. It also exposes low-level event lock helpers because `shmem.c` implements event counters on top of these primitives.

## Dependencies
- `alloc.h`
- `counter_barrier.h`

## Integration points
Included by `supervisor.h` and used throughout `shmem.c`. This header is part of the data layout of the shared `supervisor` object.

## Risks
- The sync matrix scales quadratically with the number of images.
- Cached raw pointers in `sync_t` assume the shared mapping remains valid for the process lifetime.

## Test/build signals
- High-image-count tests stress memory usage of the matrix.
- Event and `SYNC IMAGES` behavior are the main runtime checks.
