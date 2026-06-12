# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/inplace_merge_comp.pass.cpp

## Purpose
Tests comparator overload `std::inplace_merge(first, middle, last, comp)`.

## Important APIs/Data Structures
Defines `indirect_less`, movable struct `S`, `less_by_first`, and uses `std::ref` around predicates. Main APIs include `std::inplace_merge`, `std::sort`, `std::is_sorted`, and iterator adapters.

## Control Flow
The core helper creates shuffled arrays, sorts both halves with a referenced comparator, merges, and verifies sorted output. Additional coverage includes PR31166 pair ordering stability/regression and an indirect pointer comparison case.

## Dependencies
Uses `count_new.h`, `constexpr_random.h`, `test_iterators.h`, and `test_macros.h`.

## Integration Points
Exercises comparator forwarding, reference-wrapper support, move behavior, and historical regression coverage for libc++ in-place merge.

## Risks
Comparator identity and reference wrapping are part of the behavior under test; changing helper predicates can weaken coverage. Allocation and constexpr behavior may vary with implementation strategy.

## Test/Build Signals
Runtime assertions run normally; C++26 constexpr support enables `static_assert(test())`.
