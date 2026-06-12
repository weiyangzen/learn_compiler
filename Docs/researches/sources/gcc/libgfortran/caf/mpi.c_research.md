# Research: sources/gcc/libgfortran/caf/mpi.c

## Purpose
`mpi.c` is a minimal MPI-based implementation of the `libcaf` coarray runtime ABI. It predates the newer shared-memory backend and mainly covers startup, shutdown, registration, global synchronization, and error-stop behavior for multi-process coarray programs launched on MPI.

## Important APIs/data structures
- Backend globals: `caf_mpi_initialized`, `caf_this_image`, `caf_num_images`, `caf_is_finalized`, and `caf_static_list`.
- Token model: `mpi_token_t` is `void **`; each token is an array of image-local pointers gathered across all ranks.
- Implemented ABI functions: `_gfortran_caf_init`, `_gfortran_caf_finalize`, `_gfortran_caf_this_image`, `_gfortran_caf_num_images`, `_gfortran_caf_register`, `_gfortran_caf_deregister`, `_gfortran_caf_sync_all`, `_gfortran_caf_sync_images`, `_gfortran_caf_error_stop[_str]`.

## Control flow
Initialization calls `MPI_Initialized` and possibly `MPI_Init`, then caches world size/rank. Registration allocates local storage, allocates a token array, and uses `MPI_Allgather` to collect every rank’s base pointer. Static registrations are retained in `caf_static_list` for bulk cleanup at finalize. Deregistration performs a full sync, then frees local storage and the gathered token array. `SYNC ALL` maps directly to `MPI_Barrier`; `SYNC IMAGES(*)` also degenerates to a barrier, while nontrivial image subsets are explicitly unimplemented and cause an error stop.

## Dependencies
- `libcaf.h`
- MPI runtime and headers
- Standard C allocation and formatting support

## Integration points
This file is an alternate implementation of the same API exported in `libcaf.h`. The front end should not need source changes when switching between MPI and SHMEM backends.

## Risks
- Coverage is partial; many newer `libcaf` APIs from `libcaf.h` are absent.
- Nontrivial `SYNC IMAGES` is intentionally unsupported.
- Error handling uses `MPI_Abort`, which is simple but abrupt and skips graceful runtime cleanup.
- Pointer exchange assumes the gathered addresses are only meaningful within each rank’s own process semantics.

## Test/build signals
- Requires successful MPI link and launch.
- Basic coarray allocation and `SYNC ALL` tests should pass.
- Any test using richer teams, collectives, atomics, or subset sync will reveal the backend’s limited implementation surface.
