# Research: sources/llvm-project/libcxx/test/benchmarks/containers/associative/flat_multimap.bench.cpp

## Purpose
`flat_multimap.bench.cpp` adapts the shared associative-container benchmark harness to `std::flat_multimap`.

## Important APIs/Data Structures
The key API surface is `support::adapt_operations<std::flat_multimap>`, including `value_from_key`, `key_from_value`, `get_iterator`, and `rebind_alloc`. The file calls `support::associative_container_benchmarks` from `main`; additional local benchmark functions are none.

## Control Flow
`main` registers the container specialization with human-readable benchmark names, initializes Google Benchmark, runs selected benchmarks, then shuts the framework down. The adapter translates generic harness operations into the container's value/key and insertion-result conventions.

## Dependencies
Direct dependencies are `<flat_map>`, `"associative_container_benchmarks.h"`, `"../../GenerateInput.h"`, `"benchmark/benchmark.h"`; generated values come from the visible `GenerateInput` include when the mapped container stores values.

## Integration Points
This file is the per-container bridge between the common associative benchmark harness and the concrete libc++ container implementation.

## Risks
`rebind_alloc` must match the container's allocator layout, especially for flat containers with separate key and mapped vectors. Incorrect key/value extraction would benchmark the wrong operation or invalidate generic harness assumptions.

## Test/Build Signals
Signals are `REQUIRES: std-at-least-c++23`, successful construction of `std::flat_multimap<int, int>` or keyed string variants, and benchmark names emitted by the runner.
