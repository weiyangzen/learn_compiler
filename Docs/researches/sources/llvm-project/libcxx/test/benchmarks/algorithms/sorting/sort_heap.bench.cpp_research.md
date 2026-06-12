# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/sort_heap.bench.cpp

## Purpose
Benchmarks `std::sort_heap` on pre-heapified data for vector/deque and comparator variants.

## Important APIs/Data Structures
Uses `support::heap_data`, `std::less`, custom predicates, and `support::NonIntegral` conversion.

## Control Flow
The benchmark initializes 32 containers from heap-shaped data, calls `std::sort_heap` on each during timing, then restores the heap data while paused.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
The input generator must satisfy heap preconditions for meaningful `sort_heap` behavior. The benchmark does not include the cost of `make_heap`.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
