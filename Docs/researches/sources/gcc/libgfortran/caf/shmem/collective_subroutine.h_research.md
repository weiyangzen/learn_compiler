# Research: sources/gcc/libgfortran/caf/shmem/collective_subroutine.h

## Purpose
`collective_subroutine.h` defines the per-team shared state and public entry points for SHMEM collective operations.

## Important APIs/data structures
- `collsub_shared` with:
  - `curr_size`: current shared scratch-buffer size
  - `collsub_buf`: shared-memory pointer to the scratch buffer
  - `barrier`: `counter_barrier` used to synchronize collective phases
  - `mutex`: resize/ownership lock for the collective buffer
- Functions:
  - `collsub_init_supervisor`
  - `collsub_broadcast_array`
  - `collsub_reduce_array`

## Control flow
The interface implies one supervisor-time initialization step per team, then repeated collective use by worker images. Broadcast and reduction operate on `gfc_descriptor_t` values rather than raw pointers, which makes descriptor interpretation part of the implementation contract.

## Dependencies
- `alloc.h`, `counter_barrier.h`, `shared_memory.h`
- `caf/libcaf.h` for descriptor definitions

## Integration points
Embedded inside the per-team shared metadata defined in `teams_mgmt.h` and initialized from both `supervisor.c` and team-formation logic in `shmem.c`.

## Risks
- The collective scratch buffer is shared mutable state, so lifetime and resize discipline are critical.
- Because the API works on descriptors, callers must pass valid libgfortran descriptor metadata, not just raw array pointers.

## Test/build signals
- Struct layout stability matters because this object lives in shared memory.
- Broadcast and reduce tests across multiple team sizes validate the header’s implied contract.
