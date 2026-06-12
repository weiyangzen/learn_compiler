# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/is_partitioned.pass.cpp

## Purpose
Conformance coverage for the classic `std::is_partitioned` overload taking an input iterator range and predicate. It verifies true and false answers for already partitioned, not partitioned, empty, all-leading-true, and late-violating ranges, including C++20 constexpr availability through the post-C++17 guard.

## Important APIs/Data Structures
`std::is_partitioned`, `is_odd`, `unary_counting_predicate<is_odd, int>`, `cpp17_input_iterator`, `std::ref`, and `TEST_CONSTEXPR`/`TEST_STD_VER` macros. The wrapped predicate is a key data structure because it checks the algorithm does not apply the predicate more than the input length.

## Control Flow
`main` runs independent array cases, wraps raw pointers in input iterators, calls `std::is_partitioned`, and asserts both the boolean result and the predicate-call bound. The constexpr helper uses a partitioned odd/even array and a mixed odd/even array, then is validated by `static_assert` when enabled.

## Dependencies
Depends on `<algorithm>`, `<functional>`, `<iterator>`, assertions, `test_iterators.h`, `counting_predicates.h`, and `test_macros.h`. It intentionally avoids broader libc++ internals.

## Integration Points
Exercises the standard algorithm against libc++'s test iterator abstraction and counting predicate utility. It is integrated into the algorithms partition test suite as the classic non-ranges validity check.

## Risks
Regressions could include accepting non-partitioned ranges, mishandling empty ranges, scanning past the end, or evaluating the predicate too many times. The test assumes `is_odd` is deterministic and side-effect-free except for the counting wrapper.

## Test/Build Signals
Runtime `assert` checks drive normal test failure. `static_assert(test_constexpr())` is present for C++20-and-later modes (`TEST_STD_VER > 17`).
