# Research: sources/linux/tools/lib/perf/include/internal/cpumap.h

## Purpose
Defines libperf's internal representation and helpers for reference-counted CPU maps.

## Important APIs/Data Structures
`DECLARE_RC_STRUCT(perf_cpu_map)` wraps a refcounted struct with `refcnt`, `nr`, and flexible `struct perf_cpu map[]`. Internal declarations include `perf_cpu_map__alloc`, `perf_cpu_map__idx`, `perf_cpu_map__is_subset`, `perf_cpu_map__set_nr`, and inline `perf_cpu_map__refcnt`.

## Control Flow
No runtime control flow is implemented beyond `perf_cpu_map__refcnt`, which returns the address of the internal refcount through `RC_CHK_ACCESS`.

## Dependencies
Includes `linux/refcount.h`, public `perf/cpumap.h`, and `internal/rc_check.h`.

## Integration Points
Used by `cpumap.c`, `evlist.c`, and `evsel.c` for direct access to map internals that public callers cannot see.

## Risks
The internal struct is conditionally wrapped by rc-check macros, so direct field access must use `RC_CHK_ACCESS`. CPU maps are documented as sorted dense arrays; violating this breaks binary search and merge logic.

## Test/Build Signals
Builds should cover both normal and refcount-checking modes. Runtime tests should validate reference count access, allocation sizing, sorted map assumptions, and subset/index helpers through `cpumap.c`.
