# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.shift/shift_right.pass.cpp

## Purpose
This file tests classic `std::shift_right` for C++20 and later. It verifies returned iterator positions, preserved shifted values, and edge behavior when the shift amount is zero, within range length, equal to length, or larger than length.

## Important APIs/Data Structures
The API under test is `std::shift_right(first, last, n)`. The templated `test<T, Iter>()` reuses the same assertions for `int` and `MoveOnly` arrays, exercising forward, bidirectional, random-access, and pointer iterators.

## Control Flow
A loop matrix copies a prefix of a fixed integer pattern into work storage, shifts by `k`, and checks either the valid suffix or unchanged range. Additional blocks cover small concrete arrays to make boundary semantics explicit.

## Dependencies
It uses standard `<algorithm>`, `<cassert>`, `<iterator>`, and libc++ helpers `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
The test connects to libc++ iterator wrapper infrastructure to ensure the algorithm does not require stronger iterator categories than specified.

## Risks
Only the returned valid suffix is verified for positive shifts, leaving unspecified leading elements unchecked by design.

## Test/Build Signals
The lit annotations skip C++03 through C++17. Runtime calls in `main` are mirrored by `static_assert` calls to validate constexpr support.
