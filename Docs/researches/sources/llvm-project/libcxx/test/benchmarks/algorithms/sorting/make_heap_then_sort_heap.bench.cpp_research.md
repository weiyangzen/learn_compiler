# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/make_heap_then_sort_heap.bench.cpp

## Purpose
Measures combined `std::make_heap` followed by `std::sort_heap` across adversarial and standard data distributions.

## Important APIs/Data Structures
Uses sorting support generators, `std::less`, custom predicates, vector/deque containers, and NonIntegral variants.

## Control Flow
Each batch item starts from generated data. The timed loop builds a heap then sorts it; paused cleanup copies the original data back before the next batch.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
This measures the composed heap-sort path, not either algorithm alone. It includes quicksort adversarial data even though heap algorithms should not depend on quicksort pivots.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
