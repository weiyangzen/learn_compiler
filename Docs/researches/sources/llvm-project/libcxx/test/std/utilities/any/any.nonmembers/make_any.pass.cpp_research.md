# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/make_any.pass.cpp

## Purpose
This test validates `std::make_any`. It covers default construction, direct argument forwarding, initializer-list forwarding, small and large storage behavior, and exception propagation from constructors.

## Important APIs/Data Structures
The APIs under test are `make_any<T>(Args&&...)` and `make_any<T>(initializer_list<U>, Args&&...)`. The file uses helper types `small`, `large`, throwing variants, `throws_on_move`, `small_tracked_t`, `large_tracked_t`, `DisableAllocationGuard`, `assertContains`, and `assertArgsMatch`.

## Control Flow
`main` runs construction tests for small and large helper types, throwing-copy helpers, throwing-move helpers, and tracked argument helpers. With exceptions enabled, it also checks `SmallThrows` and `LargeThrows` constructor failures for both ordinary and initializer-list forms.

## Dependencies
The file includes `<any>`, `<cassert>`, `any_helpers.h`, `count_new.h`, and `test_macros.h`.

## Integration Points
`make_any` is a non-member factory that should mirror the `in_place_type` constructor and `emplace` forwarding semantics. This test cross-checks that path with allocation and argument tracking.

## Risks
The exception tests only verify propagation and do not inspect allocation cleanup directly. Small-object allocation expectations depend on helper classification and libc++'s inline storage policy.

## Test/Build Signals
The test is C++17-and-newer only. Passing requires correct contained values, no copies or moves for direct construction, expected tracked argument lists, and expected thrown `int` exceptions.
