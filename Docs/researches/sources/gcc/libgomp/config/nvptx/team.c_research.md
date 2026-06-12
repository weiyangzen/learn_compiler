# Research: sources/gcc/libgomp/config/nvptx/team.c

## Purpose
Implements NVPTX team and thread-pool management inside a GPU kernel launch when both soft-stack and uniform-SIMT support are enabled.

## Important APIs/Data Structures
- Shared globals `struct gomp_thread *nvptx_thrs` and `int __gomp_team_num`.
- Entry point `gomp_nvptx_main(void (*fn)(void *), void *fn_data)`.
- Worker loop `gomp_thread_start(struct gomp_thread_pool *pool)`.
- Team launcher `gomp_team_start(...)`.
- Uses the low-latency allocator initializer `__nvptx_lowlat_init`.

## Control Flow
- `gomp_nvptx_main` reads `%tid.y`/`%ntid.y`, has thread 0 allocate and initialize per-team thread state and thread-pool structures in stack/shared memory, optionally builds an indirect-call map, initializes the shared-memory heap, synchronizes the CTA, then runs the outlined target-region function.
- Non-master threads synchronize and enter `gomp_thread_start`, which waits on a simple barrier, runs assigned work when `thr->fn` is set, then participates in final team barrier cleanup and task finishing.
- `gomp_team_start` saves the previous thread state, initializes team and implicit-task metadata for the master, and for additional threads fills their team/task state and releases them through the pool barrier.
- `gomp_pause_host` returns `-1`, signaling unsupported functionality.
- The file ends by including generic `../../team.c`.

## Dependencies
- Enabled only under `__nvptx_softstack__ && __nvptx_unisimt__`.
- Includes `libgomp.h`, `<stdlib.h>`, `<string.h>`, shared allocator setup, and generic `../../team.c`.

## Integration Points
- This is the core entry path from compiler-generated PTX kernels into device libgomp execution.
- Coordinates with `simple-bar.h`, `allocator.c`, task code, and team APIs in `teams.c`.

## Risks
- Heavy reliance on stack allocation and shared-memory conventions makes the implementation sensitive to compiler, driver, and PTX ISA behavior.
- Comments note an NVIDIA driver bug workaround in the worker loop, indicating hardware/toolchain fragility.
- The implementation assumes a persistent CTA-style worker pool rather than dynamic thread creation.

## Test/Build Signals
- Build signal is that the feature-gated code compiles under uniform-SIMT soft-stack NVPTX.
- Runtime signal is successful execution of offloaded parallel regions, nested team setup, and low-latency allocator use.
