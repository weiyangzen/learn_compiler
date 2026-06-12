# Research: sources/llvm-project/libcxx/test/std/containers/sequences/forwardlist/forwardlist.spec/non_member_swap.pass.cpp

## Purpose
This test validates std::forward_list non-member or special-member support for `non_member_swap`, covering equality/relational comparison or swap behavior. Source comments identify the targeted standard wording as: template <class T, class Allocator> void swap(forward_list<T, Allocator>& x, forward_list<T, Allocator>& y); // constexpr since C++26

## Important APIs/Data Structures
Important APIs/data structures include `std::forward_list`, non member swap, allocator-aware list instances, member `swap`, non-member `swap`, and allocator propagation/noexcept traits. The source includes 104 runtime `assert` checks and 1 `static_assert` checks, so both observable behavior and compile-time contracts may be part of the test surface.

## Control Flow
The test builds two lists, swaps them through the targeted API, and checks that contents and allocator expectations moved or remained according to the standard. The file's control flow is intentionally small and conformance-oriented: arrange known container state, exercise the exact API under test, then validate results through assertions, static assertions, or expected diagnostics.

## Dependencies
The file depends on standard/library headers `<forward_list>`, `<cassert>`, `<iterator>`; libc++ test support headers `"test_macros.h"`, `"test_allocator.h"`, `"min_allocator.h"`.

## Integration Points
It integrates into the libc++ `forward_list` sequence-container test suite as a runtime conformance check for `non_member_swap`. The test connects public standard APIs to libc++'s portable test iterators, allocators, predicates, and assertion macros so behavior is checked across supported language modes. It also carries C++26 constexpr coverage, and C++11 allocator and move-aware coverage.

## Risks
Swap must exchange node chains cheaply while respecting allocator propagation and exception specifications. Cross-version guards are also risk points because the same source must compile correctly when features such as ranges, concepts, constexpr containers, or three-way comparison are unavailable.

## Test/Build Signals
Test/build signals are successful build and runtime execution with all `assert` checks passing, static assertions validating types, concepts, or exception specifications, and constexpr evaluation in the language modes guarded by `TEST_STD_VER`.
