# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/debug.non-strict-weak-ordering.pass.cpp

## Purpose
Checks that debug hardening detects invalid strict-weak-ordering comparators during ordered associative lookup operations.

## Important APIs/Data Structures
Defines `InvalidLess`, then exercises `std::set<int, InvalidLess>` and `std::map<int, int, InvalidLess>` operations: `find`, `upper_bound`, `lower_bound`, `equal_range`, `count`, and C++20 `contains`.

## Control Flow
For each container and operation, the test constructs a small container and expects both mutable and const lookup calls to fail through `TEST_LIBCPP_ASSERT_FAILURE` with a comparator-ordering message.

## Dependencies
Includes `<map>`, `<set>`, `<utility>`, `check_assertion.h`, and `test_macros.h`. Requires `libcpp-hardening-mode=debug` and excludes C++03 through C++14.

## Integration Points
Integrates tree lookup paths with libc++ debug-mode comparator validation.

## Risks
Invalid comparators can produce unpredictable container state; this test relies on a specific failing comparator and operation set. It does not cover insertion-time diagnostics.

## Test/Build Signals
Runtime debug-mode assertion test; every annotated lookup must abort with `Comparator does not induce a strict weak ordering`.
