# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/lexicographical_compare_three_way.bench.cpp

## Purpose
Benchmarks internal and public three-way lexicographical comparison paths.

## Important APIs/Data Structures
Defines benchmarks for internal slow and fast helpers plus `BM_lexicographical_compare_three_way<IteratorT>`. It uses `std::compare_three_way`, raw pointers, `random_access_iterator`, `cpp17_input_iterator`, and `IntPtr`.

## Control Flow
Each case creates two int vectors that differ only in the last element, forcing complete comparison, then calls the selected internal or public algorithm in the timed loop.

## Dependencies
Uses `<algorithm>`, Google Benchmark, and `test_iterators.h`; C++20 is required.

## Integration Points
Tracks libc++ algorithm internals and dispatch behavior for iterator categories.

## Risks
The benchmark references internal `std::__lexicographical_compare_three_way_*` helpers, so refactors can break it. Last-element differences omit early-exit workloads.

## Test/Build Signals
Signals include C++20 benchmark compilation, internal helper availability, and registered size ranges up to `1 << 20`.
