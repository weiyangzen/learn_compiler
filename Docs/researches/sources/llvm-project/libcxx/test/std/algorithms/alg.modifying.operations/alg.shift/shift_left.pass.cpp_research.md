# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.shift/shift_left.pass.cpp

## Purpose
This test validates classic `std::shift_left` introduced in C++20 for forward iterators. It checks returned iterator positions and retained shifted values for normal, zero, length-sized, and oversize shift counts.

## Important APIs/Data Structures
The central API is `std::shift_left(first, last, n)`. The templated `test<T, Iter>()` runs the same data cases for `int` and `MoveOnly`, proving both ordinary and move-only element support across forward, bidirectional, random-access, and raw pointer iterators.

## Control Flow
The first nested loops copy prefixes from a fixed source array into a work array and shift by all `k` values through `n + 2`. Later blocks isolate named edge cases: `n == 0`, small positive shifts, `n == len`, and `n > len`.

## Dependencies
The file uses `<algorithm>`, `<cassert>`, `<iterator>`, and libc++ helpers `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
It is part of libc++ standard algorithm conformance and relies on iterator adapter `base` equality via wrapper comparison semantics.

## Risks
The test checks only the valid range `[first, returned)`, not the unspecified tail after shifting left. Algorithm regressions that only affect discarded positions would not be caught.

## Test/Build Signals
`UNSUPPORTED` skips C++03 through C++17. `main` runs all iterator/type combinations at runtime and repeats them under `static_assert` for constexpr validation.
