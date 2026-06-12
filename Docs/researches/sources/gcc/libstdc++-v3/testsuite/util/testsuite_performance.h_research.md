# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_performance.h

## Purpose
Implements performance-measurement and reporting utilities for libstdc++ benchmarks, including wall/user/system time, resource usage, heap allocation deltas, formatted summary output, and visualization-oriented container benchmark scaffolding.

## Important APIs/data structures
- `MallocInfo` and `malloc_info()`.
- `time_counter` with `start`, `stop`, `restart`, `real_time`, `user_time`, `system_time`.
- `resource_counter` with `start`, `stop`, `allocated_memory`, `hard_page_fault`, `swapped`.
- Counter helpers `start_counters`, `stop_counters`, `clear_counters`.
- Reporting functions `report_performance` and `report_header`.
- Visualization helpers `write_viz_container`, `write_viz_data`, `write_viz_endl`.
- Benchmark driver templates `test_container`, `test_sequence`, and supporting helpers like `sequence_find_container` and `associative_find_container`.

## Control flow
- `malloc_info()` chooses a host-specific mechanism (`mallinfo2`, `mallinfo`, `sbrk`, or zeros) to snapshot heap usage.
- `time_counter` captures `times()` results and can accumulate split intervals with `restart()`.
- `resource_counter` snapshots `getrusage` and heap info before/after a benchmark region.
- `report_*` append formatted results to `libstdc++-performance.sum`.
- Visualization helpers produce parallel `.title` and `.dat` files containing compact type names and measured scores.
- `test_container` runs a benchmark loop either serially or across four POSIX threads, collects counters, writes summary output, and appends visualization data.

## Dependencies
- POSIX resource/time headers, C library allocation headers on some hosts.
- Standard headers for streams, RTTI demangling, formatting, exceptions, and strings.
- GNU extensions: `<ext/atomicity.h>`.
- Local `<testsuite_common_types.h>`.
- Optional pthread APIs when `_GLIBCXX_GCC_GTHR_POSIX_H` is defined.

## Integration points
- Supports dedicated performance tests and visualization workflows for container families generated from `testsuite_common_types.h`.
- Uses demangled type names so output files are readable by humans and post-processing tools.
- Thread-awareness is integrated into report naming via `__gnu_cxx::__is_single_threaded()`.

## Risks
- Uses deprecated or platform-specific heap APIs like `mallinfo`, so metrics vary by host and libc.
- Writes to fixed output filenames in the current working directory, which can cause collisions in parallel runs.
- Benchmark helpers assume surrounding code provides `do_loop` implementations and, for threaded runs, a pthread-capable configuration.

## Test/build signals
- Strong host dependence: Linux/glibc, FreeBSD, and threaded vs non-threaded builds collect different signals.
- Output files `libstdc++-performance.sum`, `.title`, and `.dat` are part of the expected workflow.
- This is benchmark infrastructure, not correctness infrastructure; successful compilation does not imply deterministic timing data across environments.
