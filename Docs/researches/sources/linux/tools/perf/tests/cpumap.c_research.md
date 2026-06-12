# Research: sources/linux/tools/perf/tests/cpumap.c

## Purpose
This file tests perf CPU map synthesis, formatting, merging, intersection, and equality behavior.

## Important APIs and Data Structures
It uses `perf_cpu_map`, `perf_record_cpu_map_data`, `perf_event__synthesize_cpu_map`, `cpu_map__new_data`, `cpu_map__snprint`, `perf_cpu_map__merge`, `perf_cpu_map__intersect`, and `perf_cpu_map__equal`. Callback processors validate mask, explicit CPU list, and range encodings.

## Control flow
The synthesize subtest builds representative maps and verifies the serialized event encoding and reconstructed map. Print tests parse and stringify CPU ranges. Merge and intersect helpers compare resulting counts and canonical strings. Equality checks any, empty, singleton, and pair maps.

## Dependencies
It depends on perf cpumap internals, synthetic event support, refcount helpers, and perf test macros.

## Integration points
`suite__cpu_map` registers multiple test cases with the harness. `builtin-test.c` includes this suite in generic tests.

## Risks
Tests assume exact canonical range formatting. Refcount assertions can catch ownership changes in map merge behavior. CPU range encoding choices are part of the tested contract.

## Test and Build Signals
Runtime signal is all CPU map subtests passing under `perf test "CPU map"`.
