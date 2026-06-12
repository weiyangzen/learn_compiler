# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/partial_sort.bench.cpp

## Purpose
Benchmarks `std::partial_sort` on the first half of each input range over varied data distributions.

## Important APIs/Data Structures
A wrapper calls `std::partial_sort(first,mid,last)`. Support generators provide adversarial, sorted, pipe-organ, heap, shuffled, and repeated inputs.

## Control Flow
For each size and container type, 32 containers are initialized. Timed batches partial-sort `[begin, begin+size/2)` relative to the full range and then restore the original data under paused timing.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
Only half-range partial sorting is covered. The benchmark requires random-access containers, so registrations are vector<int>, vector<NonIntegral>, and deque<int>.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
