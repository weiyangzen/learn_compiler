# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.first.not.of/pointer_size_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_first_not_of(const charT* s, size_type pos, size_type n) const`, including C++20 `constexpr` behavior. It focuses on the overload where only the first `n` characters of the pointer form the rejected set.

## Important APIs/Data Structures
The central API is `basic_string::find_first_not_of(pointer, pos, n)`. The important data values are `S::size_type` positions, explicit set lengths `n`, return indexes, and `S::npos`; the pointer argument is supplied from string literals but is intentionally length-bounded.

## Control Flow
The templated helper asserts the overload is `noexcept`, checks the exact result, and validates that non-`npos` results are within `[pos, size())`. `test0` through `test3` enumerate combinations over empty, 5-character, 10-character, and 20-character strings, with set lengths from zero through and beyond the source literal's meaningful spans. `test_string` executes all groups for each allocator configuration.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It uses libc++ macros for constexpr annotation, standard-version gating, and `noexcept` assertions.

## Integration Points
This file covers the length-aware C pointer overload in the negative first-membership family. It is important for integrations where a search set may contain embedded nulls or where callers intentionally restrict the pointer range.

## Risks
The main risk is treating the pointer as null-terminated instead of respecting `n`, especially when `n == 0`. Position clamping and `pos > size()` behavior are also covered heavily by the generated case table.

## Test/Build Signals
Passing requires exact result indexes for every enumerated case at runtime and in C++20 constant evaluation. A regression usually appears as an assertion mismatch in the affected position/length combination.
