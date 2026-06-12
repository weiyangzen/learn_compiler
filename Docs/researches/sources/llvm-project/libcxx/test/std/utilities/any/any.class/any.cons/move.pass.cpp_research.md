# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.cons/move.pass.cpp

## Purpose
This test validates `std::any` move construction. It confirms that move construction is `noexcept`, handles empty objects, transfers small and large stored values without copying, and does not invoke a throwing move operation for dynamically stored `throws_on_move`.

## Important APIs/Data Structures
The main API is `std::any::any(std::any&&) noexcept`. The test uses `small`, `large`, and `throws_on_move` helpers, object counters, `assertContains`, `assertEmpty`, `DisableAllocationGuard`, and `LIBCPP_ASSERT` for libc++-specific destructive move behavior.

## Control Flow
`main` performs a static assertion for nothrow move construction, then runs small and large move tests, empty move tests, and exception-safety checks. `test_move` constructs an `any`, moves it into another under an allocation guard, and verifies the destination contains the value while no copies occur. `test_move_does_not_throw` verifies pointer transfer for a type whose actual move constructor would throw.

## Dependencies
The file includes `<any>`, `<utility>`, `<type_traits>`, `<cassert>`, `any_helpers.h`, `count_new.h`, and `test_macros.h`.

## Integration Points
It exercises libc++'s move manager for inline and heap-backed `any` storage. The `LIBCPP_ASSERT` checks document libc++'s stronger expectation that moves are destructive, while the portable assertions allow a moved-from `any` to retain a valid value.

## Risks
The moved-from state of `std::any` is partly implementation-specific; the test therefore mixes standard expectations with libc++ assertions. Exception coverage is disabled under `TEST_HAS_NO_EXCEPTIONS`.

## Test/Build Signals
The file is a C++17-and-newer `.pass.cpp` test. Passing requires compile-time `noexcept` validation, no unexpected allocations during the move path, and correct object lifetime counters.
