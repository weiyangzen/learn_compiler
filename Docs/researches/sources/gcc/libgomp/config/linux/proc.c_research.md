# Research: sources/gcc/libgomp/config/linux/proc.c

## Purpose
Implements Linux-specific processor counting and dynamic thread-count heuristics, with affinity awareness when `pthread_getaffinity_np` is available.

## Important APIs/Data Structures
- Globals `gomp_cpuset_size`, `gomp_cpusetp`, and internal `gomp_get_cpuset_size` cache affinity-mask storage.
- `gomp_cpuset_popcount` counts set CPUs in a `cpu_set_t`.
- Public runtime hooks: `gomp_init_num_threads`, `gomp_dynamic_max_threads`, `omp_get_num_procs`.

## Control Flow
- `gomp_init_num_threads` tries to size and allocate a cpuset, queries current thread affinity, and sets `gomp_global_icv.nthreads_var` from allowed CPUs.
- On `EINVAL`, it grows the cpuset buffer and retries; on failure it falls back to one thread or `_SC_NPROCESSORS_ONLN`.
- `get_num_procs` prefers current affinity if no explicit place list is active; otherwise it uses `gomp_available_cpus` or `sysconf`.
- `gomp_dynamic_max_threads` subtracts the 15-minute load average from available processors and clamps to at least one.

## Dependencies
- Includes `libgomp.h`, `proc.h`, `<unistd.h>`, `<stdlib.h>`, and optional load-average headers.
- Uses libgomp allocation helpers, ICV state, places data, and affinity globals.

## Integration Points
- Determines default OpenMP thread counts during runtime startup.
- Feeds `OMP_DYNAMIC` decisions and `omp_get_num_procs`.
- Shares cpuset data with other Linux affinity code via `proc.h`.

## Risks
- Affinity-query failure paths must avoid oversized allocations and leave globals in a consistent state.
- The load-average heuristic is intentionally simplistic and may under- or over-subscribe on modern systems.
- Behavior changes when `gomp_places_list` is active because per-thread affinity no longer reflects usable CPUs.

## Test/Build Signals
- Requires affinity APIs only when configure enabled `HAVE_PTHREAD_AFFINITY_NP`.
- Runtime validation comes from `omp_get_num_procs`, default-thread-count behavior, and affinity-restricted launches.
