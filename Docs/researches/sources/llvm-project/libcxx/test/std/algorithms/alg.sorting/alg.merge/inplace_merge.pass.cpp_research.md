# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/inplace_merge.pass.cpp

## Purpose
Tests classic `std::inplace_merge(first, middle, last)` without a custom comparator.

## Important APIs/Data Structures
Uses instrumented movable struct `S`, `std::inplace_merge`, `std::sort`, `std::is_sorted`, `support::shuffle`, allocation counting, `bidirectional_iterator`, and `random_access_iterator`.

## Control Flow
`test_one` allocates an array, fills it with ordered values, shuffles, sorts both halves, merges in place, and validates first/last values plus sortedness. Higher-level helpers vary range size and split point across iterator categories and constexpr randomness. A final vector scenario exercises allocation-sensitive behavior.

## Dependencies
Depends on `count_new.h`, `constexpr_random.h`, `test_iterators.h`, and `test_macros.h`.

## Integration Points
Validates libc++ in-place merge for bidirectional/random-access iterators, move semantics, allocation paths, and C++26 constexpr readiness.

## Risks
Dynamic allocation inside constexpr-gated helpers and allocation-count checks are sensitive to implementation strategy.

## Test/Build Signals
Runtime assertions always run; `static_assert(test())` appears under C++26 constexpr support.
