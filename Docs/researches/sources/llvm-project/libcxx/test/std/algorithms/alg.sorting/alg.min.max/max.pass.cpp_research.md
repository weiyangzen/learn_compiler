# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/max.pass.cpp

## Purpose
Tests `std::max(const T&, const T&)` default comparison and reference selection.

## Important APIs/Data Structures
Uses `std::max`, integer variables, and helper `test` that compares returned object addresses.

## Control Flow
`main()` checks equal, increasing, and decreasing pairs in both argument orders. Equal values must return the first argument, verified by address identity.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Validates classic min/max tie-breaking semantics and constexpr availability for scalar values.

## Risks
Only `int` is tested, so user-defined comparison side effects are outside this file's scope.

## Test/Build Signals
Runtime assertions always run; C++14+ adds `static_assert` checks.
