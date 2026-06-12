# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/debug_less.pass.cpp

## Purpose
This test validates normal and edge-case behavior of libc++'s internal `std::__debug_less` wrapper, which checks comparator strict-weak-ordering consistency in debug hardening mode.

## Important APIs/Data Structures
The file defines comparator and value helper types for normal ordering, invalid ordering, and algorithms like `lower_bound`/`upper_bound` where the comparator is not required to support reversed argument order. Assertions are performed through `check_assertion.h`.

## Control Flow
`main` runs cases where `__debug_less` should transparently return the comparator result and cases where it should not attempt unsupported reversed calls. It also verifies expected assertion behavior for invalid comparisons where relevant.

## Dependencies
It includes `<algorithm>`, uses debug hardening, requires Unix headers, and excludes C++03. The test references a known issue around `lower_bound` and `upper_bound` not requiring strict weak ordering across reversed argument forms.

## Integration Points
The file covers internal comparator-checking wrappers that sorting and searching algorithms use in libc++ debug builds.

## Risks
Because this is an internal wrapper test, implementation renames or validation strategy changes can affect it. Over-eager reversed comparison checks could reject valid heterogeneous comparators.

## Test/Build Signals
Passing indicates debug comparator validation catches real inconsistency while preserving algorithm-specific comparator requirements.
