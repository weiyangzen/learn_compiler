# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/fill_n.bench.cpp

## Purpose
Benchmarks `std::fill_n` over vector, deque, list, and vector<bool>.

## Important APIs/Data Structures
Defines `std_fill_n`, a templated registration lambda for normal containers, and a vector<bool> case.

## Control Flow
Benchmarks construct containers of the requested size and repeatedly call `fill_n(c.begin(), size, x)` with optimization barriers around input, value, and result storage.

## Dependencies
Uses algorithms, containers, iterators, vectors, Google Benchmark, `GenerateInput.h`, and `test_macros.h`.

## Integration Points
Complements `fill.bench.cpp` for count-based fill performance and bit-iterator handling.

## Risks
Count and container size must stay synchronized. Same-value refilling can hide write costs if barriers are insufficient.

## Test/Build Signals
Signals include normal sizes 32, 50, 1024, 8192 and vector<bool> range 64 to `1 << 20`.
