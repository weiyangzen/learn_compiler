# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/next_permutation/check_type.cc

## Purpose
This file is a compile-only signature test that checks the algorithm accepts the intended iterator, predicate, comparator, and return-type combinations. The main operations under test are std::next_permutation.

## Important APIs/Data Structures
Algorithm entry points exercised: next_permutation. Local test entry points/helpers: predicate, test1, test2. Important local types or aliases: S, X, __gnu_test::bidirectional_iterator_wrapper. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints.

## Control Flow
Control flow stays at compile time. Small helper functions accept wrapped iterators and return the algorithm result directly, so any mismatch in iterator, predicate, comparator, or return type fails during template substitution.

## Dependencies
Direct headers: `<algorithm>`, `testsuite_iterators.h`.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
Type-only checks can miss behavioral regressions because successful compilation does not guarantee correct runtime ordering, partitioning, or movement semantics.

## Test/Build Signals
DejaGnu directives: `dg-do compile`.
