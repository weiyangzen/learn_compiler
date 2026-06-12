# Research: sources/linux/tools/perf/bench/evlist-open-close.c

## Purpose
This file benchmarks the cost of repeatedly creating, opening, mmaping, enabling/disabling, munmapping, closing, and deleting perf evlists. It is an internals benchmark for perf event setup overhead.

## Important APIs/Data Structures
- `bench_evlist_open_close()` is the command entry point.
- `bench__create_evlist()` builds and configures an evlist from an event string and optional UID filter.
- `bench__do_evlist_open_close()` performs one measured open/mmap/enable/disable/munmap/close cycle.
- `bench_evlist_open_close__run()` repeats the cycle and computes timing stats.
- `opts` is a static `struct record_opts` configured for dummy perf recording defaults.

## Control Flow
The entry point parses event, target, UID, event-repeat, and iteration options, validates the target, repeats the event string `nr_events` times, and calls the run helper. The run helper creates one evlist for reporting CPU/thread/event/fd counts, deletes it, then performs each timed iteration by creating a fresh evlist, opening and mapping it, enabling/disabling it, unmapping/closing it, updating stats, and deleting it. Average and standard deviation in microseconds are printed at the end.

## Dependencies
The file depends on perf evlist/evsel, parse-events, record options, target validation, thread/cpu maps, strbuf, stats, debug output, Linux perf event UAPI, and parse-options.

## Integration Points
It is exposed through `bench.h` as `bench_evlist_open_close` and uses generic perf record configuration paths, making it a direct measurement of internal evlist setup behavior.

## Risks
The benchmark creates fresh evlists every iteration, so failures must correctly delete partially built objects. Error messages in `bench__do_evlist_open_close()` use `errno`, which must still reflect the failing perf helper. The repeated event-string builder sizes for comma separators and terminator; mistakes would alter parse workload.

## Test/Build Signals
Build signal is perf bench internals compilation with parse-events and record support. Runtime signals include valid runs with `dummy`, repeated events, `--all-cpus`, CPU/PID/TID/UID filters, and expected errors for invalid event or target selectors.
