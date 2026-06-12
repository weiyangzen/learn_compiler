# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/remove_copy.bench.cpp

## Purpose
Benchmarks `std::remove_copy` and `std::remove_copy_if` over vector, deque, and list for prefix and alternating patterns.

## Important APIs/Data Structures
Defines `std_remove_copy`, `std_remove_copy_if`, and registration lambdas using distinct generated values, input containers, and output vectors.

## Control Flow
Prefix benchmarks build half removable values followed by half retained values. Sprinkled benchmarks alternate removable and retained values. Timed loops copy retained elements into output and hide inputs, outputs, removed value, and result.

## Dependencies
Uses algorithms, containers, iterators, strings, vectors, Google Benchmark, and `GenerateInput.h`.

## Integration Points
Complements `remove.bench.cpp` by measuring non-mutating remove-copy algorithms and predicate variants.

## Risks
Output storage is reused and overwritten unevenly depending on retained count. Predicate barriers add per-element overhead.

## Test/Build Signals
Signals include twelve registrations across containers, variants, and patterns at sizes 32, 50, 1024, and 8192.
