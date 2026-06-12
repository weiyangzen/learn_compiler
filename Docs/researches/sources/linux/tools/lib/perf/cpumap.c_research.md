# Research: sources/linux/tools/lib/perf/cpumap.c

## Purpose
Implements libperf CPU map construction, reference counting, querying, merging, and intersection.

## Important APIs/Data Structures
Uses internal `struct perf_cpu_map` with refcount, length, and sorted `struct perf_cpu` entries. Public APIs include `perf_cpu_map__new_any_cpu`, `perf_cpu_map__new_online_cpus`, `perf_cpu_map__new`, `perf_cpu_map__new_int`, `perf_cpu_map__get`, `perf_cpu_map__put`, `perf_cpu_map__cpu`, `perf_cpu_map__nr`, min/max/has/equal helpers, `perf_cpu_map__merge`, and `perf_cpu_map__intersect`.

## Control Flow
CPU maps are allocated with flexible arrays and refcount 1. Online maps prefer sysfs `devices/system/cpu/online`, falling back to `sysconf`. String parsing accepts ranges like `0-7`, rejects duplicates and invalid ordering, then sorts and trims. Lookup uses binary search. Merge handles subset shortcuts or standard sorted merge. Intersect returns retained originals for subset cases or builds a new sorted map.

## Dependencies
Depends on refcount helpers, `perf/cpumap.h`, internal rc checking, sysfs API, libc allocation/string parsing, and kernel-style warning/assert macros.

## Integration Points
Evlist/evsel map propagation and perf event opening rely on CPU maps for dense CPU indices and the special any-CPU value `-1`.

## Risks
Parsing rejects duplicate CPUs as invalid. `MAX_NR_CPUS` only warns for high CPU IDs while `INT16_MAX` is the hard limit. NULL maps are treated as empty/any in some APIs, so callers must understand semantics.

## Test/Build Signals
Tests should cover sysfs fallback, range parsing, invalid strings, duplicate rejection, any-CPU maps, refcount put/get, subset/merge/intersect behavior, min/max, and binary-search lookup.
