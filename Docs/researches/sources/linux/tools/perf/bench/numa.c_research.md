# Research: sources/linux/tools/perf/bench/numa.c

## Purpose
This file implements `perf bench numa mem`, a NUMA-sensitive memory workload generator. It creates configurable process/thread hierarchies, binds CPU and memory placement, exercises global/process/thread memory regions with several access patterns, and reports throughput, runtime spread, and optional convergence latency.

## Important APIs/Data Structures
- `bench_numa()` is the benchmark entry point.
- `struct params` contains all parsed workload, placement, memory size, access-pattern, THP, convergence, and verbosity options.
- `struct global_info` is shared process memory holding global data, pshared synchronization, thread metadata, stop flags, and copied parameters.
- `struct thread_data` records per-task binding, process/thread identity, private data pointer, progress, timings, CPU location, and result metrics.
- Key helpers include `alloc_data`, `parse_setup_cpu_list`, `parse_setup_node_list`, `do_work`, `worker_thread`, `worker_process`, `__bench_numa`, and `bench_all`.

## Control Flow
`bench_numa()` initializes defaults, parses options, and either runs the built-in suite or one workload. `__bench_numa()` calls `init()` to allocate shared state, parse memory sizes, allocate global data, initialize pshared synchronization, initialize per-task CPU masks, and apply CPU/node binding lists. It forks `nr_proc` children; each child creates `nr_threads` pthreads. Each worker binds to its configured CPU mask and memory node, allocates thread-private memory, optionally waits at a serialized start barrier, then loops until loop/time/convergence stop conditions. Each loop touches global, process, thread, and locked process memory according to read/write/backward/random/memset settings, updates current CPU and bytes done, emits convergence progress from the last task, and records runtime/resource usage. The parent waits for children, aggregates bytes and per-thread runtime, prints metrics, and frees shared state.

## Dependencies
The benchmark depends on libnuma (`numa.h`, `numaif.h`), perf parse-options, perf mutex/cond wrappers with process-shared support, perf sysfs helpers, cloexec/header utilities, pthreads, fork/wait, mmap/madvise, sched affinity, resource usage, prctl task names, and Linux NUMA/time constants.

## Integration Points
`bench_numa()` is declared in `bench.h` and selected by the perf bench numa command. The built-in `tests` array invokes the same parser through `run_bench_numa()`, so suite cases exercise normal command-line handling. Shared result fields in `global_info` bridge child-process work back to the parent.

## Risks
The code uses `BUG_ON` heavily, so invalid topology, allocation, affinity, or NUMA policy failures abort rather than degrade gracefully. CPU and node list parsers support compact syntaxes (`-`, `_`, `#`, `x`) that can be easy to misconfigure. `free_data()` unmaps aligned pointers with the original requested byte count, while `alloc_data()` maps extra alignment space and returns an aligned address; this pattern depends on the surrounding assumptions. Results are highly sensitive to THP availability, NUMA topology, CPU hotplug state, and scheduler behavior.

## Test/Build Signals
Build requires libnuma headers/libraries and pthread/process-shared synchronization support. Runtime signals include successful `perf bench numa mem` with explicit memory size, CPU and memnode binding diagnostics, built-in suite execution with `-a`, convergence output with `-c`/`-m`, and clear "Test not applicable" messages for insufficient CPUs/nodes or offline CPUs.
