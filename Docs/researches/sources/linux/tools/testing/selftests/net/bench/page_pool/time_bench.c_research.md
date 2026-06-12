# Research: sources/linux/tools/testing/selftests/net/bench/page_pool/time_bench.c

## Purpose
This file implements generic in-kernel timing helpers for the page-pool benchmark module. It records TSC and wall-clock timing, has partial PMU support, and can run benchmark functions either in a single loop or concurrently across CPUs.

## Important APIs/Data Structures
The implementation operates on `struct time_bench_record`, `struct time_bench_sync`, and `struct time_bench_cpu` from `time_bench.h`. It uses `perf_event_create_kernel_counter`, `ktime_get_real_ts64`, `div_u64_rem`, completions, atomics, kthreads, CPU masks, and kernel logging.

## Control Flow
`time_bench_loop()` initializes a record, calls the benchmark callback, calculates derived stats, and prints per-element timing. `time_bench_calc_stats()` computes intervals, per-call cycles, nanoseconds, elapsed seconds, and optional PMU IPC. Concurrent execution spawns one kthread per selected CPU, waits until all are blocked on a completion, releases them together, waits for completion, stops kthreads, and prints per-CPU/average stats with `time_bench_print_stats_cpumask()`.

## Dependencies
It depends on architecture TSC helpers declared inline in the header, kernel timekeeping, optional PMU/perf infrastructure, scheduler/kthread APIs, and module logging.

## Integration Points
It is linked into `bench_page_pool.ko` and called by `bench_page_pool_simple.c`.

## Risks
PMU configuration is marked broken. TSC use is architecture-specific via the header. Concurrent cleanup has a noted weak path if kthread startup fails.

## Test/Build Signals
Successful benchmarks produce `Type:<name> Per elem:` dmesg lines. Build failures may indicate missing architecture support for inline assembly or perf/kthread symbols.
