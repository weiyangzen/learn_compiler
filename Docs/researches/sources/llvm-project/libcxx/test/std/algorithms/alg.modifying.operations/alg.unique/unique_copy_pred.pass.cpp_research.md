# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/unique_copy_pred.pass.cpp

## Purpose
This test validates legacy predicate overload `std::unique_copy(first,last,result,pred)`, including exact predicate invocation counts for small duplicate patterns.

## Important APIs/Data Structures
The target API is `std::unique_copy` with `count_equal` predicate. `count_equal::count` is a static counter used to assert exactly `last - first - 1` predicate calls for nonempty ranges.

## Control Flow
`test<InIter, OutIter>()` repeats the same duplicate-shape matrix as the non-predicate test, resetting `count_equal::count` before every call. It checks returned output position, copied prefix, and predicate count. `main` expands over input and output iterator wrappers.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<iterator>`, and helper headers `test_macros.h` and `test_iterators.h`.

## Integration Points
This complements `unique_copy.pass.cpp` by exercising predicate dispatch and complexity guarantees in the classic algorithm API.

## Risks
The predicate only models equality on comparable test values and does not cover stateful non-static predicate instances beyond the global counter.

## Test/Build Signals
Runtime assertions cover all combinations. C++20 constexpr support is checked through `static_assert(test_constexpr())`.
