# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.cons/move_assign_noexcept.pass.cpp

## Purpose
This libc++ conformance test covers the `std::basic_string` noexcept specification of move assignment.

## Important APIs/Data Structures
Important APIs and data structures include type traits, allocator propagation traits, and `noexcept`/`ASSERT_NOEXCEPT` checks. The file also uses `std::basic_string` aliases and libc++ test helpers to compare content, allocator state, and overload availability. The source comment identifies the exercised declaration as: `basic_string& operator=(basic_string&& c) allocator_traits<allocator_type>::propagate_on_container_move_assignment::value || allocator_type::propagate_on_container_move_assignment::value && is_nothrow_move_assignable<allocator_type>::value); // constexpr since C++20`.

## Control Flow
The test is organized around templated helper functions that construct or assign strings from representative inputs, then assert content, size/capacity, allocator, and invariant properties. `main` runs the runtime path and enables constexpr or compile-time checks when the standard mode supports them.

## Dependencies
The file depends on `<string>`, `<cassert>`, `"test_macros.h"`, `"test_allocator.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This file belongs to the constructor/assignment coverage for `std::basic_string`, tying overload participation, allocator behavior, and standard-version gates back to the public `<string>` interface. The same patterns are reused by adjacent CTAD, range, move/copy, and string-view tests.

## Risks
The main risks are overload ambiguity, incorrect allocator propagation, regressions across SSO and non-SSO storage, source object invalidation for copy/move paths, and missing exception or constraint behavior in older/newer standard modes.

## Test/Build Signals
Build/test signals include C++20 constexpr helper coverage, compile-time `static_assert` checks, test allocator instrumentation, lit `UNSUPPORTED` feature gates. Runtime success is indicated by all `assert` checks passing under the libc++ test runner. Compile-time success is indicated by the type traits or constexpr `static_assert` expressions remaining valid in the gated language modes. Lit constraints/directives recorded in the file: `UNSUPPORTED: c++03`.
