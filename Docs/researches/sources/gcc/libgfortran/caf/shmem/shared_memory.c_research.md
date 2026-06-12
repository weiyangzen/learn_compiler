# Research: sources/gcc/libgfortran/caf/shmem/shared_memory.c

## Purpose
`shared_memory.c` creates and manages the common mapped memory region used by all SHMEM images. It abstracts platform differences between POSIX shared memory/mmap and Windows file mappings while preserving offset-based pointer stability.

## Important APIs/data structures
- Environment helpers `shared_memory_set_env` and `shared_memory_get_env`
- Allocation helpers `shared_memory_get_mem_with_alignment`, `shared_memory_get_master`
- Lifecycle functions `shared_memory_init`, `shared_memory_prepare`, `shared_memory_cleanup`
- Shared metadata `global_shared_memory_meta` at offset zero

## Control flow
Initialization distinguishes the supervisor from worker images via environment variables. The supervisor creates the shared object, sizes it, maps it, and records the chosen base address in the environment so workers can attempt the same mapping. Workers reopen the existing object and map it at the shared base. If a worker cannot map at the required address on POSIX, it exits with code `210`, signaling the supervisor to restart it. Shared allocation is simple bump-pointer allocation over `meta->used`; `shared_memory_prepare` is a memory barrier hook rather than an active remap operation.

## Dependencies
- `allocator.h`, `shared_memory.h`, `supervisor.h`
- POSIX `shm_open`/`mmap` or Windows mapping APIs

## Integration points
Every SHMEM data structure ultimately resides in this mapped region. `supervisor.c` bootstraps it, `allocator.c` carves it up, and all shared pointer macros in headers assume its offset-based model.

## Risks
- Correctness depends on all images mapping the region at the same base address.
- The bump allocator never shrinks and relies on the higher-level allocator for reuse.
- Environment-variable transport of the base address is platform-sensitive and restart-heavy on systems with unstable mapping behavior.

## Test/build signals
- Startup failures, restart loops, or exit code `210` are direct signals.
- Large coarray workloads validate the chosen default mapping size and alignment behavior.
