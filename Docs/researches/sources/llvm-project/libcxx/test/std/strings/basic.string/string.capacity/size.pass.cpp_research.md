# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/size.pass.cpp

## Purpose
This test covers `basic_string::size() const`, checking empty, short, and long string lengths in runtime and C++20 constexpr contexts.

## Important APIs/Data Structures
The API under test is `S::size()` returning `S::size_type`. The templated helper constructs `std::string` and `basic_string` with `min_allocator` and compares the returned size with known literal lengths. The source comment identifies the exercised declaration as: `size_type size() const; // constexpr since C++20`.

## Control Flow
Each `test_string` instantiation constructs representative strings and calls a small `test` helper that asserts `s.size() == expected`. The main function runs the runtime test and, in C++20 and later, a `static_assert` constexpr pass.

## Dependencies
The file depends on `<string>`, `<cassert>`, `"test_macros.h"`, `"min_allocator.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This test integrates with the libc++ string capacity test suite and guards the observable contract of `size.pass.cpp` across standard strings and allocator-specialized `basic_string` instantiations. It also feeds implementation-specific confidence through invariant and ASan checks where present.

## Risks
The main risk is regression in size bookkeeping across empty, SSO, and heap-backed strings. Because this file only observes size, it depends on constructors and literal initialization being correct enough to establish the tested states.

## Test/Build Signals
Build/test signals include C++20 constexpr helper coverage, compile-time `static_assert` checks, `min_allocator` coverage. Runtime success is indicated by all `assert` checks passing under the libc++ test runner. Compile-time success is indicated by the type traits or constexpr `static_assert` expressions remaining valid in the gated language modes.
