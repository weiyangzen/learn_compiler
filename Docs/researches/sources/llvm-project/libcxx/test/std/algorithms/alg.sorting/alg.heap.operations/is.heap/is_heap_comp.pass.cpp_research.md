# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/is_heap_comp.pass.cpp

## Purpose
Validates `std::is_heap(first, last, comp)` with `std::greater<int>`, effectively checking min-heap ordering. The test also cross-checks every `is_heap` result against `std::is_heap_until` reaching `last`.

## Important APIs/Data Structures
Uses `<algorithm>` heap inspection APIs, `std::greater<int>`, raw `int` arrays, and `random_access_iterator<int*>` from the libc++ test iterator utilities. `TEST_CONSTEXPR` covers constexpr behavior after C++17.

## Control Flow
`test()` enumerates many binary sequences of sizes 0 through 6 and asserts that the comparator-based heap predicate agrees with `is_heap_until`. `main()` runs the runtime test and, in newer standards, the constexpr smoke test.

## Dependencies
Depends on `test_macros.h` for standard-version gates and `test_iterators.h` for iterator adapter coverage.

## Integration Points
This file exercises libc++'s classic non-ranges heap implementation and verifies compatibility between `is_heap` and `is_heap_until`.

## Risks
The exhaustive literal arrays are easy to desynchronize from expected heap behavior. The header comment omits the comparator overload, while the implementation tests it.

## Test/Build Signals
Assertions run in normal libc++ test execution; constexpr checks are enabled when `TEST_STD_VER > 17`.
