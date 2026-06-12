# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/debug_three_way_comp.inconsistent.pass.cpp

## Purpose
This C++20 debug-hardening test ensures libc++'s internal `std::__debug_three_way_comp` asserts when a three-way comparator returns inconsistent ordering results.

## Important APIs/Data Structures
The test defines `AlwaysLess`, `AlwaysGreater`, and `InconsistentEquals` comparator types. These return comparison category values that violate expected consistency when arguments are swapped or equal.

## Control Flow
`main` wraps each bad comparator in `__debug_three_way_comp` and invokes it inside `TEST_LIBCPP_ASSERT_FAILURE` checks. Each invocation is expected to terminate through the assertion mechanism.

## Dependencies
The file includes `<algorithm>`, `<iterator>`, and `check_assertion.h`. Lit requires debug hardening and excludes pre-C++20.

## Integration Points
It targets libc++'s three-way comparator debugging support used by algorithms that consume C++20 comparison categories.

## Risks
Assertion wording and internal wrapper names are implementation details. The important risk is allowing a comparator that reports contradictory ordering to pass unchecked in debug mode.

## Test/Build Signals
Passing confirms inconsistent three-way comparators produce hardening assertions.
