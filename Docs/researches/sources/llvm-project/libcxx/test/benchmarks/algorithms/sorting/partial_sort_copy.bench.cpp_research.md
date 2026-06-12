# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/partial_sort_copy.bench.cpp

## Purpose
Benchmarks `std::partial_sort_copy` into an output half the size of the input for several input patterns.

## Important APIs/Data Structures
A wrapper calls `std::partial_sort_copy(first,last,dfirst,dlast)`. Inputs cover vector, deque, list, and NonIntegral vector cases.

## Control Flow
The setup constructs the source container from generated data and an output vector of `size/2`. Timed iterations copy the smallest half in sorted order into output and protect the result iterator.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
Unlike `partial_sort`, the input is not restored because it is not mutated. Output reuse excludes allocation costs.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
