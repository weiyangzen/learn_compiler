# Research: sources/gcc/libgfortran/caf/shmem/supervisor.c

## Purpose
`supervisor.c` bootstraps and supervises the SHMEM backend’s multi-process execution model. The supervisor process creates shared state, spawns worker images, tracks their status, and reacts to abnormal exits or restart requests.

## Important APIs/data structures
- Globals `local` and `this_image`
- Environment-driven helpers:
  - `get_image_num_from_envvar`
  - `get_image_restarts_limit`
  - `get_memory_size_from_envvar`
- Initialization path `ensure_shmem_initialization`
- Process management via `supervisor_main_loop`
- POSIX helper `startWorker` and `kill_all_images`

## Control flow
`ensure_shmem_initialization` is the main split point:
1. Allocate `image_local`, determine page size, image count, and shared-memory size.
2. Initialize and map the shared-memory region.
3. If `GFORTRAN_ENV_IMAGE_NUM` is set, attach as a worker, bind allocator/sync state, and join the initial team.
4. Otherwise initialize as supervisor, create the master structures, and prepare synchronization state.

`supervisor_main_loop` then sets shared-memory environment variables, spawns one process per image, and waits for child termination. Exit code `210` means “retry because the shared region did not map at the required base”; other nonzero exits mark failures, update shared counters, and wake synchronization waiters.

## Dependencies
- `caf_error.h`
- `supervisor.h`, `teams_mgmt.h`, `thread_support.h`
- OS process APIs (`fork/execve/wait`, or Windows process APIs)

## Integration points
This file is the control-plane companion to `shared_memory.c` and `shmem.c`. It defines the lifetime model that lets the rest of the SHMEM backend treat images as cooperating worker processes over shared memory.

## Risks
- Startup depends heavily on environment variables and stable shared-memory mapping.
- Restart loops can mask deeper mapping or OS resource issues.
- Child-status handling affects failed-image semantics and the correctness of later sync/health checks.

## Test/build signals
- End-to-end coarray startup is the main signal.
- Environment variables `GFORTRAN_NUM_IMAGES`, `GFORTRAN_SHARED_MEMORY_SIZE`, and restart-limit settings materially change behavior and should be covered in system tests.
