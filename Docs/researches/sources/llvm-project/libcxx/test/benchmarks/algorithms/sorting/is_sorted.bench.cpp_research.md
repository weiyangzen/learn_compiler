# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/is_sorted.bench.cpp

## Purpose
Benchmarks `std::is_sorted` and predicate overloads on already sorted vector, deque, and list data.

## Important APIs/Data Structures
Wrappers call `std::is_sorted` with and without a custom `<` predicate. Data generation uses random values sorted into a vector before constructing the target container.

## Control Flow
Each benchmark builds sorted input once, constructs the container, and repeatedly calls the selected algorithm while protecting the container and result.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
The sorted case is worst-case traversal for successful sortedness. It does not cover early unsorted exits or descending data.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
