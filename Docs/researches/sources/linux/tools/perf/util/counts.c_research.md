# Research: sources/linux/tools/perf/util/counts.c

## Purpose
Allocates, resets, and frees per-CPU/per-thread count storage for perf event selectors.

## Important APIs/data structures
Exports `perf_counts__new`, `perf_counts__delete`, `perf_counts__reset`, `evsel__reset_counts`, `evsel__alloc_counts`, and `evsel__free_counts`. Uses `struct xyarray` for both `perf_counts_values` and boolean loaded flags.

## Control flow
Allocation creates the container, then an xyarray for values and another for loaded flags, cleaning up on partial failure. Evsel allocation sizes arrays from `evsel__cpus(evsel)` and `perf_thread_map__nr(evsel->core.threads)`.

## Dependencies
Depends on evsel, perf CPU/thread maps, `xyarray`, errno, stdlib/string, and zalloc.

## Integration points
Used by counting/stat paths to store read values per CPU and thread for each event selector.

## Risks
Callers must allocate counts before using inline accessors. Reset clears both loaded flags and values. Allocation assumes evsel CPU and thread maps are initialized.

## Test/build signals
Test allocation dimensions, partial allocation failure, reset clearing loaded states, and evsel free nulling the pointer.
