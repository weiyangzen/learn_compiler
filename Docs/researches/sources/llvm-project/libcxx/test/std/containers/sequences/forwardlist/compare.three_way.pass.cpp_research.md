# Research: sources/llvm-project/libcxx/test/std/containers/sequences/forwardlist/compare.three_way.pass.cpp

## Purpose
This C++20 test validates three-way comparison support for std::forward_list. Source comments identify the targeted standard wording as: template<class T, class Allocator> synth-three-way-result<T> operator<=>(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y); // constexpr since C++26

## Important APIs/Data Structures
Important APIs are `operator<=>`, equality comparison, lexicographical comparison behavior, and comparison category propagation from element types. The source includes 2 runtime `assert` checks and 1 `static_assert` checks, so both observable behavior and compile-time contracts may be part of the test surface.

## Control Flow
The test compares lists with equal values, differing values, and differing lengths, then checks that the synthesized result category and ordering match standard sequence comparison rules. The file's control flow is intentionally small and conformance-oriented: arrange known container state, exercise the exact API under test, then validate results through assertions, static assertions, or expected diagnostics.

## Dependencies
The file depends on standard/library headers `<cassert>`, `<forward_list>`; libc++ test support headers `"test_container_comparisons.h"`. Visible lit directives include `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
It integrates into the libc++ `forward_list` sequence-container test suite as a runtime conformance check for `compare.three_way`. The test connects public standard APIs to libc++'s portable test iterators, allocators, predicates, and assertion macros so behavior is checked across supported language modes. It also carries C++26 constexpr coverage, and C++20 comparison/concepts coverage.

## Risks
Wrong comparison dispatch can produce non-lexicographical results or expose three-way comparison when element types do not support it. Cross-version guards are also risk points because the same source must compile correctly when features such as ranges, concepts, constexpr containers, or three-way comparison are unavailable.

## Test/Build Signals
Test/build signals are successful build and runtime execution with all `assert` checks passing, static assertions validating types, concepts, or exception specifications, and lit feature directives constraining where the test is meaningful.
