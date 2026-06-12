# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.functions/ascii.pass.cpp

## Purpose
This runtime test verifies `std::format` width handling when libc++ is built without Unicode support. It ensures Unicode-looking input is treated by byte or code-unit length rather than Unicode display width.

## Important APIs/data structures
The test uses `std::format`, `assert`, narrow string literals with UTF-8 encodings, and wide string literals when wide characters are available. The tested format pattern is centered alignment with `*` fill and explicit width.

## Control flow
`main` calls `test_char()` and, when enabled, `test_wchar_t()`. Each helper runs many assertions over code points from one-byte through four-byte encodings and selected wide ranges.

## Dependencies
It includes `<format>`, `<cassert>`, `<vector>`, and `test_macros.h`. It is unsupported before C++20, requires `libcpp-has-no-unicode`, and XFAILs if floating-point `to_chars` availability is missing.

## Integration points
The file exercises the public formatting functions under libc++'s ASCII-only mode. It is a counterpart to Unicode-aware width tests and documents fallback behavior for display width estimation.

## Risks
The assertions are sensitive to build configuration and platform `wchar_t` width. If Unicode support is enabled, these expectations intentionally do not apply.

## Test/build signals
Passing signal is a runtime run with all `assert(std::format(...) == expected)` checks satisfied. Failures indicate ASCII-mode width estimation changed or Unicode handling leaked into a no-Unicode build.
