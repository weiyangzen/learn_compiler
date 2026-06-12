# Research: sources/linux/tools/lib/perf/include/perf/cpumap.h

## Purpose
Declares libperf's public CPU map API and iteration macros.

## Important APIs/Data Structures
Defines `struct perf_cpu` as an int16 CPU wrapper and `struct perf_cache`. Declares opaque `struct perf_cpu_map`. Public functions create maps from any CPU, online CPUs, CPU-list strings, or a single CPU; get/put references; merge and intersect maps; query CPU by index, count, empty/any status, min/max, membership, equality, and any-CPU presence. Macros iterate all CPUs, skip the any-CPU value, or iterate indices.

## Control Flow
The header implements only loop macros; creation and query behavior is in `cpumap.c`. Iteration repeatedly calls `perf_cpu_map__cpu` and `perf_cpu_map__nr`.

## Dependencies
Includes `perf/core.h`, bool, and stdint. Exported APIs use `LIBPERF_API`.

## Integration Points
Used by libperf users to specify CPU placement for perf events and by internal evlist/evsel propagation.

## Risks
The special CPU value `-1` represents any CPU and can be present in maps. `perf_cpu_map__nr(NULL)` semantics make an empty map look iterable as one any-CPU entry. Callers must distinguish CPU numbers from map indices.

## Test/Build Signals
Public API tests should cover all constructors, refcounting, iteration macros, any/empty semantics, merge/intersect, and string parsing through `perf_cpu_map__new`.
