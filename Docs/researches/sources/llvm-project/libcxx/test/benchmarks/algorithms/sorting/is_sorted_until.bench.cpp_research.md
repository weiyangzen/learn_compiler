# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/is_sorted_until.bench.cpp

## Purpose
Benchmarks `std::is_sorted_until` and predicate overloads on fully sorted vector, deque, and list ranges.

## Important APIs/Data Structures
Wrappers call `std::is_sorted_until` with and without a custom comparator. Setup mirrors `is_sorted.bench.cpp` with generated and sorted data.

## Control Flow
The timed loop checks the whole sorted range and records the returned end iterator. Registered sizes are 8, 1024, and 8192.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
Because the range is sorted, the algorithm reaches the end every time. Early-failure behavior is not represented.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
