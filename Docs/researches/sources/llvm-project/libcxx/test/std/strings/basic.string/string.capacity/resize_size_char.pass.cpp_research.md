# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/resize_size_char.pass.cpp

## Purpose
This libc++ conformance test exercises `basic_string::resize(size_type, charT)`, including shrinking, growing with a fill character, zero-size transitions, long-string storage, and the `length_error` path when the requested size exceeds `max_size()`.

## Important APIs/Data Structures
The core API under test is `S::resize(n, c)`. The helper template uses `S::size_type`, `S::value_type`, equality comparison, `max_size()`, libc++ `__invariants()`, and `is_string_asan_correct` to validate both standard-visible state and implementation annotations. The source comment identifies the exercised declaration as: `void resize(size_type n, charT c); // constexpr since C++20`.

## Control Flow
Each case copies an input string into `test`, calls `resize` when the requested size is valid, and compares the resulting string with an expected value. For oversized requests, the non-constant-evaluation path verifies that `std::length_error` is thrown instead of mutating successfully.

## Dependencies
The file depends on `<string>`, `<stdexcept>`, `<cassert>`, `"test_macros.h"`, `"min_allocator.h"`, `"asan_testing.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This test integrates with the libc++ string capacity test suite and guards the observable contract of `resize_size_char.pass.cpp` across standard strings and allocator-specialized `basic_string` instantiations. It also feeds implementation-specific confidence through invariant and ASan checks where present.

## Risks
The sensitive areas are capacity transitions across SSO and heap-backed storage, correct insertion of the fill character, preserving existing prefixes when growing, and keeping ASan annotations consistent after reallocation or shrinkage. Exception behavior is also gated away from constant evaluation, so runtime and constexpr coverage differ.

## Test/Build Signals
Build/test signals include C++20 constexpr helper coverage, compile-time `static_assert` checks, libc++ internal string invariant checks, ASan string annotation checks, exception-path coverage, `min_allocator` coverage, `safe_allocator` coverage. Runtime success is indicated by all `assert` checks passing under the libc++ test runner. Compile-time success is indicated by the type traits or constexpr `static_assert` expressions remaining valid in the gated language modes.
