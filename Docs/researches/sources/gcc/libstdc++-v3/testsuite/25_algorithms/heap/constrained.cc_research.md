# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/heap/constrained.cc

## Purpose
C++20 ranges/constrained overload coverage for make_heap, pop_heap, push_heap, sort_heap, is_heap, is_heap_until, is_sorted, validating iterator/sentinel, range, comparator, and projection handling against the ranges algorithm entry points.

## Important APIs/Data Structures
Algorithms under test: `make_heap`, `pop_heap`, `push_heap`, `sort_heap`, `is_heap`, `is_heap_until`, `is_sorted`. Ranges entry points: `std::ranges::make_heap`, `std::ranges::pop_heap`, `std::ranges::push_heap`, `std::ranges::sort_heap`, `std::ranges::is_heap`, `std::ranges::is_heap_until`, `std::ranges::is_sorted`. Key local test functions: `test01()`, `test02()`, `test03()`. Harness helpers come from `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.

## Control Flow
`main()` runs the local test helpers in file order. Helpers use `VERIFY(...)` to assert return values, output ordering, iterator positions, or preserved stability. `static_assert(...)` checks enforce constant-evaluation behavior at compile time. The test usually covers both iterator/sentinel and whole-range overloads, then compares returned iterators or resulting ranges against expected boundaries and content.

## Dependencies
Standard headers: `<algorithm>`, `<random>`, `<ranges>`. libstdc++ testsuite headers: `<testsuite_hooks.h>`, `<testsuite_iterators.h>`. DejaGnu directives constrain execution via `dg-do run { target c++20 }`, `dg-require-cstdint ""`.

## Integration Points
Integrated into the libstdc++ runtime testsuite as a `dg-do run` case, so behavior is validated through exit status and `VERIFY` failures. The source bridges classic algorithm semantics to the C++20 ranges front-end, including projections, sentinels, and constrained overload participation. Historical anchors called out by the source include `PR libstdc++/100795 - ranges::heap algos should not use std::heap directly`.

## Risks
The ranges coverage is narrow to the chosen wrappers and projections; other iterator categories or borrowed-range cases might still regress.

## Test/Build Signals
Primary pass signal is successful execution with no `VERIFY` failures. `static_assert` adds compile-time behavioral validation.
