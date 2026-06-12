# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.is_permutation/is_permutation_pred.pass.cpp

## Purpose
This libc++ conformance test validates predicate-taking `std::is_permutation` overloads, including the C++14 four-iterator form and the C++20 constexpr path. It checks that permutation detection respects the supplied binary predicate rather than requiring `operator==`.

## Important APIs/Data Structures
The file exercises `std::is_permutation(first1,last1,first2,pred)` and, under C++14 and later, `std::is_permutation(first1,last1,first2,last2,pred)`. Local helpers include `counting_equals`, non-equality-comparable `S`, predicate `eq`, `forward_iterator`, and `std::equal_to`.

## Control Flow
`main` enumerates many small integer arrays covering empty prefixes, one- and two-element ranges, repeated values, reordered values, mismatches, and length mismatches. It calls the three-iterator overload where valid and conditionally calls the four-iterator overload, then runs constexpr checks in C++20-capable modes.

## Dependencies
The test depends on `<algorithm>`, `<functional>`, `<iterator>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. Version gates use `TEST_STD_VER` to select C++14 and C++20-only expectations.

## Integration Points
It integrates with libc++'s algorithm test suite for non-modifying sequence operations and stresses forward-iterator dispatch. The deleted `S::operator==` case links the test to overload resolution and predicate forwarding behavior.

## Risks
The exhaustive small-array matrix is verbose and easy to accidentally weaken when refactoring. Three-iterator overload checks assume the second range is long enough; only the four-iterator overload can validate length mismatch directly. Predicate-count globals are not central to the assertions, so complexity regressions are mostly covered by separate tests.

## Test/Build Signals
Passing signals include correct true/false permutation results for duplicate-heavy inputs, no accidental use of deleted equality, C++14 length-aware overload behavior, and successful `static_assert(test_constexpr())` when constexpr algorithms are enabled.
