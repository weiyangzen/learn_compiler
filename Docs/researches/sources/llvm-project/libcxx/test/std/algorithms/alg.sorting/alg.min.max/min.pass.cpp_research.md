# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/min.pass.cpp

## Purpose
Tests `std::min(const T&, const T&)` default comparison and reference tie-breaking.

## Important APIs/Data Structures
Uses `std::min`, integer variables, and address comparisons in helper `test`.

## Control Flow
Equal, increasing, and decreasing pairs are checked in both argument orders. Equal inputs must return the first argument by reference.

## Dependencies
Uses `<algorithm>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Validates classic min semantics and constexpr support for scalar references.

## Risks
Only `int` and default comparison are covered here.

## Test/Build Signals
Runtime assertions always run; C++14+ adds static constexpr checks.
