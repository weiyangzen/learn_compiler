# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.any_of/pstl.any_of.pass.cpp

## Purpose
This PSTL test verifies execution-policy overloads of `std::any_of` for result correctness and overload SFINAE.

## Important APIs/Data Structures
The API is `std::any_of(policy, first, last, pred)`. `EXECUTION_POLICY_SFINAE_TEST(any_of)` validates policy constraints, and `Test<Iter>` runs behavior checks for each policy and forward iterator wrapper.

## Control Flow
The test covers all-match true, no value above threshold false, empty range false, no satisfying element, exactly one satisfying element, one/two element ranges, and a 100-element vector with one matching value near the end.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<vector>`, and libc++ helpers for execution policies, iterators, macros, and type iteration.

## Integration Points
This file exercises libc++ PSTL dispatch for nonmodifying predicate algorithms.

## Risks
The test verifies logical result only, not actual scheduling or predicate ordering under parallel policies.

## Test/Build Signals
Unsupported before C++17 and when incomplete PSTL is disabled. SFINAE static assertions and runtime checks provide the build signals.
