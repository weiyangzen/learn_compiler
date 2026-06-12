# Research: sources/gcc/libgomp/config/nvptx/allocator.c

## Purpose
Implements NVPTX-specific OpenMP allocator and memspace behavior, including low-latency allocation from shared memory.

## Important APIs/Data Structures
- Imports `../../basic-allocator.c` under `BASIC_ALLOC_PREFIX __nvptx_lowlat` to create a shared-memory heap manager.
- Core helpers: `nvptx_memspace_alloc`, `nvptx_memspace_calloc`, `nvptx_memspace_free`, `nvptx_memspace_realloc`, `nvptx_memspace_validate`.
- References `.shared` symbol `__nvptx_lowlat_pool`.
- Uses OpenMP memspace handles such as `omp_low_lat_mem_space`.

## Control Flow
- Each allocate/free/reallocate helper branches on the memspace.
- For `omp_low_lat_mem_space`, it converts the shared symbol to an address with `cvta.shared.u64` and delegates to the prefixed basic allocator.
- Standard predefined memspaces fall back to device `malloc`/`calloc`/`realloc`/`free`.
- Non-standard memspaces return `NULL`.
- Validation rejects low-latency allocations when PTX ISA is too old or the access trait demands visibility to all threads.
- Macro hooks then pull in the generic `../../allocator.c` implementation using these target-specific primitives.

## Dependencies
- Includes `libgomp.h`, `<stdlib.h>`, `../../basic-allocator.c`, and `../../allocator.c`.
- Depends on PTX ISA version macros and OpenMP allocator constants.

## Integration Points
- Supplies device-side support for OpenMP allocator APIs and memspace traits.
- The shared-memory heap is initialized by `gomp_nvptx_main` in `team.c`.

## Risks
- The low-latency heap is per-kernel-launch scratch space, so allocations do not outlive kernel execution.
- Shared memory cannot satisfy access modes that require global visibility.
- Included generic allocator logic relies on these macros being complete and semantically correct.

## Test/Build Signals
- Build signal is successful inclusion of the shared allocator sources under NVPTX.
- Runtime signal is correct behavior of `omp_alloc`/`omp_free` on device, especially for `omp_low_lat_mem_space`.
