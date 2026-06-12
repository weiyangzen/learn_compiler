# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/copy_n.bench.cpp

## Purpose
Benchmarks `std::copy_n` for normal containers and aligned or unaligned vector<bool> bit iterators.

## Important APIs/Data Structures
Defines `std_copy_n` and generic registrations for vector, deque, list, and vector<bool> cases.

## Control Flow
Normal benchmarks generate random containers and repeatedly call `copy_n(c.begin(), n, out.begin())`. Vector<bool> cases copy from a precomputed first iterator into aligned output begin or `out.begin() + 4`.

## Dependencies
Uses algorithms, containers, iterators, Google Benchmark, `GenerateInput.h`, and `test_macros.h`.

## Integration Points
Tracks libc++ `copy_n` implementation performance and vector<bool> specialization behavior.

## Risks
Iterator/count consistency is essential, especially with vector<bool> offsets. Generated input cost is outside timing.

## Test/Build Signals
Signals include normal-container range 8 to `1 << 20`, vector<bool> range 64 to `1 << 20`, and successful execution.
