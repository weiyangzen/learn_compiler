# Research: sources/linux/tools/perf/bench/synthesize.c

## Purpose

This file implements `perf bench internals synthesize`, a benchmark for perf's synthetic event generation path. It measures how long `__machine__synthesize_threads()` takes to synthesize thread-related events for the current perf process or for a CPU target.

## Important APIs and Data Structures

Global benchmark options include `min_threads`, `max_threads`, `single_iterations`, `multi_iterations`, `run_st`, and `run_mt`. `event_count` is an `atomic_t` incremented by `process_synthesized_event()`, which acts as a dummy synthetic-event callback.

The core APIs are `__perf_session__new()`, `perf_env__init()`, `thread_map__new_by_pid()`, `__machine__synthesize_threads()`, `perf_set_singlethreaded()`, `perf_set_multithreaded()`, and perf `struct stats` helpers for averages and standard deviations.

## Control Flow

`bench_synthesize()` parses options and defaults to single-threaded mode if neither `--st` nor `--mt` is selected. `run_single_threaded()` creates a perf session and thread map for the current process, then runs `do_run_single_threaded()` twice: once without data mmap synthesis and once with data mmap synthesis.

`do_run_single_threaded()` repeats the synthesis loop `single_iterations` times, counting synthesized events and collecting runtime statistics. `run_multi_threaded()` chooses a max thread count from online CPUs when unspecified, iterates from `min_threads` to `max_threads`, toggles perf's threading mode, and calls `do_run_multi_threaded()`. The multi-threaded path creates a fresh session for each iteration and synthesizes events for target CPU `0`.

## Dependencies

The file depends on perf session, target, thread map, synthetic event, stats, debug, tool, and util helpers. It uses Linux atomic helpers, `gettimeofday()`, `sysconf(_SC_NPROCESSORS_ONLN)`, and time constants from `<linux/time64.h>`.

## Integration Points

`bench_synthesize()` is registered by `builtin-bench.c` as `internals/synthesize`. It exercises the same synthetic event generation routines used by commands such as `perf record` during startup, but with a local callback that only counts events.

## Risks

The benchmark measures wall-clock time and is sensitive to the host's task count, CPU topology, and concurrent load. Multi-threaded mode creates and destroys sessions repeatedly, so session allocation cost is included. If `max_threads` is lower than `min_threads`, no multi-threaded iterations run and the code does not issue a dedicated diagnostic. Event averages divide by the observed event count, so a synthesis path producing no events would be problematic.

## Test and Build Signals

Build coverage requires perf's synthetic event and session infrastructure. Runtime smoke tests are `perf bench internals synthesize`, `perf bench internals synthesize --st`, and `perf bench internals synthesize --mt --min-threads 1 --max-threads 2 --multi-iterations 1`. Successful output reports average synthesis time, average event count, and average time per event.
