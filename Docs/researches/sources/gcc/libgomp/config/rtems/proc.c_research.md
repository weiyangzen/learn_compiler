# Research: sources/gcc/libgomp/config/rtems/proc.c

## Purpose
Implements RTEMS-specific processor counting and initialization of scheduler-scoped thread-pool reservoirs from the `GOMP_RTEMS_THREAD_POOLS` environment variable.

## Important APIs/Data Structures
- Globals `gomp_thread_pool_reservoirs` and thread-local `gomp_tls_rtems_data`.
- Helpers: `allocate_thread_pool_reservoirs`, `allocate_thread_pool_reservoir`, `parse_thread_pools`, `init_thread_pool_reservoirs`.
- Public hooks: `gomp_init_num_threads`, `gomp_dynamic_max_threads`, `omp_get_num_procs`.

## Control Flow
- `gomp_init_num_threads` sets the default thread count from `omp_get_num_procs()` and then parses the reservoir environment variable.
- `init_thread_pool_reservoirs` walks a colon-separated configuration string and creates scheduler-indexed reservoirs.
- `parse_thread_pools` parses `count`, optional `$priority`, and mandatory `@scheduler-name`, calling `gomp_fatal` on malformed input.
- `allocate_thread_pool_reservoir` allocates a combined block for `count` pools plus the reservoir metadata, initializes semaphore/spin-lock state, and preloads the reservoir stack.
- `gomp_dynamic_max_threads` simply clamps requested threads to online CPUs.

## Dependencies
- Includes `libgomp.h`, `pool.h`, `<errno.h>`, `<stdlib.h>`, `<string.h>`, and `<unistd.h>`.
- Uses RTEMS scheduler APIs such as `_Sched_Count`, `_Sched_Index`, and `_Sched_Name_to_index`.

## Integration Points
- Supplies runtime startup behavior unique to RTEMS and backs the reservoir-based pool logic in `pool.h`.

## Risks
- Environment parsing is strict and fatal on error, which is appropriate for an embedded runtime but unforgiving.
- Reservoir allocation combines heterogeneous objects in one block, so size math must remain exact.
- Thread-local reservoir binding and scheduler indexing assume RTEMS scheduler topology is stable at runtime.

## Test/Build Signals
- Build signal is successful compilation against RTEMS scheduler internals.
- Runtime signal is correct interpretation of `GOMP_RTEMS_THREAD_POOLS` and bounded thread-pool reuse.
