# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/debug_less.inconsistent.pass.cpp

## Purpose
This debug-hardening test confirms `std::__debug_less` asserts when a comparator is inconsistent and violates strict weak ordering.

## Important APIs/Data Structures
It defines `MyType<ID>` values, cross-ID `operator<`, and `BadComparator<ValueType>`. The test invokes `std::__debug_less<BadComparator<...>>` through assertion-checking helpers.

## Control Flow
`main` constructs comparator wrappers and calls them with values arranged so that the comparator's reported ordering is inconsistent. The expected result is a libc++ assertion failure rather than a returned comparison result.

## Dependencies
The file includes `<algorithm>`, `<iterator>`, and `check_assertion.h`. Lit requires Unix headers and debug hardening, and excludes C++03.

## Integration Points
It exercises libc++'s internal debug comparator wrapper used by algorithms to validate comparator consistency in hardened debug builds.

## Risks
The test depends on internal API names and assertion behavior. If debug comparator validation is broadened or moved, this test may need adjustment while preserving the invalid-comparator scenario.

## Test/Build Signals
Passing means inconsistent comparator calls are detected by `__debug_less` under debug hardening.
