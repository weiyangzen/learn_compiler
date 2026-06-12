# Research: sources/gcc/libgomp/icv.c

## Purpose
`icv.c` implements the OpenMP API entry points that read or mutate internal control variables for threads, tasks, scheduling, binding, places, and default allocators.

## Important APIs/Data Structures
- Setters/getters for core ICVs: `omp_set_num_threads`, `omp_set_dynamic`, `omp_set_nested`, `omp_set_schedule`, `omp_set_max_active_levels`, `omp_get_*` variants.
- Place/affinity APIs: `omp_get_num_places`, `omp_get_place_num`, `omp_get_partition_num_places`, `omp_get_partition_place_nums`.
- Allocator APIs in this file: `omp_set_default_allocator`, `omp_get_default_allocator`.
- Central data path is `struct gomp_task_icv`, accessed through `gomp_icv(true/false)`.

## Control Flow
- Most setters take the current task's ICV if one exists, otherwise they write through the lazy `gomp_new_icv` path exposed by `gomp_icv(true)`.
- `omp_set_nested` and `omp_set_max_active_levels` clamp nesting to `gomp_supported_active_levels`.
- `omp_set_schedule` validates the schedule kind, normalizes chunk-size rules (`static` can keep zero, `dynamic/guided` force at least one), then stores both kind and chunk size.
- Place-related getters lazily call `gomp_init_affinity` when the current thread has not yet been assigned a place.
- Default allocator getters fall back to the process-global `gomp_def_allocator` when the thread state still contains `omp_null_allocator`.

## Dependencies
- Depends on `libgomp.h` and `gomp-constants.h`.
- Uses thread/team state through `gomp_thread()` and affinity helpers such as `gomp_init_affinity`.
- Reads environment-seeded globals such as `gomp_places_list`, `gomp_def_allocator`, and `gomp_cancel_var`.

## Integration Points
- This is the C OpenMP API surface that Fortran wrappers forward into.
- The global/default values it exposes are initialized in `env.c`.
- Loop scheduling code consumes the stored `run_sched_var` and `run_sched_chunk_size` indirectly through later runtime setup.

## Risks
- ICV semantics are task-sensitive, so calling the wrong accessor path can accidentally mutate task-local rather than process-global state.
- Affinity getters have lazy side effects and depend on correct thread initialization.
- Schedule normalization is user-visible; any divergence from the OpenMP spec becomes an observable API bug.

## Test/Build Signals
- Public API file with many alias exports; good target for API regression tests.
- Branches around place initialization, schedule kind validation, and max-active-level clamping are the highest-signal paths.
- This file is light on compile-time variability compared with `env.c`, so runtime tests matter more than build probes.
