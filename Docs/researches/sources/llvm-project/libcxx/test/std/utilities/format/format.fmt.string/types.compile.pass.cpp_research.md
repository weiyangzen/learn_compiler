# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.fmt.string/types.compile.pass.cpp

## Purpose
This compile-only test verifies the standard aliases `std::format_string` and `std::wformat_string`.

## Important APIs/Data Structures
The tested aliases expand to `std::basic_format_string<char, type_identity_t<Args>...>` and `std::basic_format_string<wchar_t, type_identity_t<Args>...>`. The assertions cover empty, one-argument, two-argument, and three-argument packs.

## Control Flow
The file contains `static_assert(std::same_as<...>)` checks for narrow aliases and conditionally wide aliases.

## Dependencies
It includes `<format>`, `<concepts>`, and `test_macros.h`. It skips unsupported pre-C++20 modes and non-libc++ C++20 extension gaps.

## Integration Points
These aliases are used in formatting function signatures for compile-time format string checking. Alias correctness is part of the public API surface.

## Risks
Type alias drift can break user overload resolution or diagnostics even if `basic_format_string` itself works. Wide-character support is platform-gated.

## Test/Build Signals
Success is clean compilation. Any mismatch appears as a static assertion failure.
