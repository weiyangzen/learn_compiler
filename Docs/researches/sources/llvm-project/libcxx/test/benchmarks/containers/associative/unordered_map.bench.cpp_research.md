# Research: sources/llvm-project/libcxx/test/benchmarks/containers/associative/unordered_map.bench.cpp

## Purpose
`unordered_map.bench.cpp` adapts the shared associative-container benchmark harness to `std::unordered_map`.

## Important APIs/Data Structures
The key API surface is `support::adapt_operations<std::unordered_map>`, including `value_from_key`, `key_from_value`, `get_iterator`, and `rebind_alloc`. The file calls `support::associative_container_benchmarks` from `main`; additional local benchmark functions are `BM_map_find_string_literal`.

## Control Flow
`main` registers the container specialization with human-readable benchmark names, initializes Google Benchmark, runs selected benchmarks, then shuts the framework down. The adapter translates generic harness operations into the container's value/key and insertion-result conventions.

## Dependencies
Direct dependencies are `<unordered_map>`, `<utility>`, `"associative_container_benchmarks.h"`, `"../../GenerateInput.h"`, `"benchmark/benchmark.h"`; generated values come from the visible `GenerateInput` include when the mapped container stores values.

## Integration Points
This file is the per-container bridge between the common associative benchmark harness and the concrete libc++ container implementation.

## Risks
`rebind_alloc` must match the container's allocator layout, especially for flat containers with separate key and mapped vectors. Incorrect key/value extraction would benchmark the wrong operation or invalidate generic harness assumptions.

## Test/Build Signals
Signals are `UNSUPPORTED: c++03, c++11, c++14, c++17`, successful construction of `std::unordered_map<int, int>` or keyed string variants, and benchmark names emitted by the runner.
