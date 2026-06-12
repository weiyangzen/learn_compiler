# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/make_heap.bench.cpp

## Purpose
Benchmarks `std::make_heap` over multiple input distributions and value/container types.

## Important APIs/Data Structures
Uses support generators from sorting `common.h`, `std::less`, custom predicate lambdas, vector<int>, vector<NonIntegral>, and deque<int>. Batch size is 32.

## Control Flow
For each distribution, the benchmark copies source data into 32 containers, times `std::make_heap` on each batch item, then pauses timing and restores original data.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
Batch restoration is required because heap construction mutates input. NonIntegral conversion checks non-arithmetic comparator paths but only stores an int internally.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
