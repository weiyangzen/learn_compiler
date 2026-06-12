# Research: sources/gcc/libgomp/config/mingw32/proc.c

## Purpose
Implements processor counting and dynamic thread heuristics for MinGW using Win32 affinity APIs.

## Important APIs/Data Structures
- Internal helper `count_avail_process_cpus()` counts bits in the current process affinity mask.
- Public hooks: `gomp_init_num_threads`, `gomp_dynamic_max_threads`, `omp_get_num_procs`.

## Control Flow
- `count_avail_process_cpus` calls `GetProcessAffinityMask`; on success it population-counts `process_cpus`, otherwise falls back to `1`.
- `gomp_init_num_threads` seeds `gomp_global_icv.nthreads_var` from that count.
- `gomp_dynamic_max_threads` clamps the current thread request to currently available CPUs.

## Dependencies
- Includes `libgomp.h` and `windows.h`.

## Integration Points
- Sets default OpenMP thread counts and backs `omp_get_num_procs` on Windows targets built with MinGW.

## Risks
- The heuristic ignores system load because Windows lacks an equivalent `getloadavg` path here.
- Affinity mask width is tied to `DWORD_PTR`, so large-group CPU topologies are not modeled beyond that API.

## Test/Build Signals
- Build signal is successful Win32 API compilation.
- Runtime signal is correct behavior when process affinity is restricted.
