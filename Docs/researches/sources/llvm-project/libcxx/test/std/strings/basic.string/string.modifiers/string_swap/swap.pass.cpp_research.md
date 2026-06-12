# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_swap/swap.pass.cpp

## Purpose
This libc++ test validates the member `basic_string::swap` modifier. It checks that swapping two strings exchanges contents correctly across empty, short, medium, long, and allocator-varied strings while preserving internal invariants and ASan annotations.

## Important APIs/Data Structures
The central API is `void basic_string::swap(basic_string&)`, marked constexpr since C++20 in the test comment. The test uses `std::string`, `basic_string` with `min_allocator`, `safe_allocator`, and `operator_hijacker_allocator`, plus libc++ internal `__invariants()` and `is_string_asan_correct` checks.

## Control Flow
The helper `test` copies both input strings, calls `s1.swap(s2)`, verifies libc++ invariants on both objects, asserts contents were exchanged, and checks ASan annotations. `test_string` supplies a grid of string lengths from empty through long heap-backed strings. `test()` runs the grid for each allocator type, and `main` also `static_assert`s the wrapper in C++20-and-later modes.

## Dependencies
The file includes `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`, plus `test_macros.h`, `min_allocator.h`, `asan_testing.h`, and `operator_hijacker.h`. The operator hijacker allocator helps catch implementations that accidentally depend on unqualified operators.

## Integration Points
This member-swap test pairs with the nonmember `swap` test and the ASan-specific swap test. It protects `basic_string` representation transitions and allocator-general code paths used by many higher-level string operations.

## Risks
Swap code is representation-sensitive: SSO-to-heap, heap-to-heap, and allocator-specialized paths can each regress independently. Internal invariant checks are libc++-specific, so this test is both conformance and implementation validation. A missed constexpr path would only be caught in C++20-and-later builds.

## Test/Build Signals
Passing signals are successful runtime assertions, successful `LIBCPP_ASSERT` invariant/ASan checks, and successful `static_assert(test())` in C++20-and-later modes.
