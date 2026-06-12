# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/merge.pass.cpp

## Purpose
Tests classic `std::merge` without a comparator for input ranges and output iterators.

## Important APIs/Data Structures
Uses `std::merge`, `cpp17_input_iterator`, `cpp17_output_iterator`, forward/bidirectional/random-access iterator adapters, and `MoveOnly` support gated by standard mode.

## Control Flow
`test4` merges two sorted arrays in both input orders into an output buffer and checks exact output plus returned output iterator. Nested template helpers enumerate iterator and output iterator combinations, and `test()` coordinates the matrix.

## Dependencies
Depends on `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
Verifies classic merge's iterator-category generality and returned output iterator contract.

## Risks
The data set is compact and does not directly test stability with duplicate identities. Output overlap is not covered because `merge` requires a separate destination.

## Test/Build Signals
Runtime assertions run; C++20 enables `static_assert(test())`.
