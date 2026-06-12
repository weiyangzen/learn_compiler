# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partition_copy/check_type.cc

## Purpose
This file is a compile-only signature test that checks the algorithm accepts the intended iterator, predicate, comparator, and return-type combinations. The main operations under test are std::partition_copy.

## Important APIs/Data Structures
Algorithm entry points exercised: partition_copy. Local test entry points/helpers: pred_function, test1, test2. Important local types or aliases: X, Z1, Z2, pred_obj, __gnu_test::input_iterator_wrapper, __gnu_test::output_iterator_wrapper. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints.

## Control Flow
Control flow stays at compile time. Small helper functions accept wrapped iterators and return the algorithm result directly, so any mismatch in iterator, predicate, comparator, or return type fails during template substitution.

## Dependencies
Direct headers: `<algorithm>`, `testsuite_iterators.h`.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
Type-only checks can miss behavioral regressions because successful compilation does not guarantee correct runtime ordering, partitioning, or movement semantics.

## Test/Build Signals
DejaGnu directives: `dg-do compile { target c++11 }`.
