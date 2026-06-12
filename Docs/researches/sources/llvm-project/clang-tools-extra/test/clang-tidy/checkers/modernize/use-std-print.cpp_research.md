# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print.cpp

## Purpose
This lit test exercises the `modernize-use-std-print` clang-tidy check over C++23 `printf` and `fprintf` migration cases. It verifies insertion of `<print>`, conversion to `std::print` or `std::println`, and diagnostics for unsupported or unsafe translations.

## Important APIs/Data Structures
The test uses C APIs `printf`, `fprintf`, `std::printf`, `stderr`, format macros from `<inttypes.h>`, primitive integer/floating/pointer types, enums, a small iterator template, and `std::string`. The expected replacements encode `{}` formatting, escaped braces, width and precision arguments, strict-mode casts, and stream-target overloads for `fprintf`.

## Control Flow
Functions group scenarios: simple string literals, newline detection, return-value use, unsupported format specifiers, raw strings, integers, unsigned integers, chars, bases, floats, pointers, positional arguments, field width and precision, flags, enums, and macros. Calls whose result participates in an expression are intentionally mostly left unchanged.

## Dependencies
The file depends on `%check_clang_tidy`, C++23-or-later mode, `-fexceptions`, command-line `PRI_*` macro definitions, and two check configurations: `StrictMode: true` and `StrictMode: false`.

## Integration Points
This is a high-coverage regression surface for printf-format parsing, token spelling preservation, fix-it generation, include insertion, and strict compatibility behavior in the modernize module.

## Risks
Risk concentrates around format semantics: signedness casts, length modifiers, `%n`/`%m`, escaped braces, raw strings, macro-expanded format strings, and preserving behavior when the original call's integer return value is used.

## Test/Build Signals
Passing signals are the `CHECK-MESSAGES`, `CHECK-FIXES`, `STRICT`, and `NOTSTRICT` expectations. Failures indicate changed diagnostics, changed fix-it spelling, missing `<print>`, or incorrect rejection of non-convertible calls.
