# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/stable_sort.bench.cpp

## Purpose
Benchmarks `std::stable_sort` over multiple input distributions, including a fallback path where temporary allocation fails.

## Important APIs/Data Structures
Uses sorting support generators, `std::stable_sort`, vector/deque containers, NonIntegral conversion, and a temporary-buffer failure mechanism in the second block.

## Control Flow
The normal block sorts 32 restored containers per batch. The allocation-failure block repeats the same data matrix under conditions that force the algorithm to use its in-place fallback, then restores data during paused timing.

## Dependencies
Depends on `sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h` for data distributions and `GenerateInput.h` indirectly through that benchmark family.

## Integration Points
Integrates with the sorting benchmark suite by sharing generator names and registering distribution-specific benchmark names.

## Risks
The allocation-failure benchmark depends on libc++ test hooks and may not represent ordinary builds. Stable sort mutates input, so restoration correctness is essential.

## Test/Build Signals
Signals include compiling in C++20-capable modes after `UNSUPPORTED` exclusions and running registered size arguments 8, 1024, and 8192 unless the file states otherwise.
