# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print-absl.cpp

## Purpose
This test validates `modernize-use-std-print` for Abseil `PrintF` and `FPrintF` calls.

## Important APIs/Data Structures
It declares `absl::PrintF` and `absl::FPrintF`, uses `FILE *`, string headers, and examples with newline-ending formats, namespace imports, strict-mode signedness cases, and return-value uses.

## Control Flow
The check runs in C++23-or-later mode with `StrictMode` true and false. Calls whose return values are unused are rewritten to `std::print` or `std::println`; calls whose return values are returned are left unchanged.

## Dependencies
It depends on `<cstdio>`, `<string.h>`, `<string>`, C++23 print APIs, Abseil-like variadic template declarations, and the printf-to-format converter.

## Integration Points
The test covers Abseil function matching, stream/file argument handling for `FPrintF`, newline-to-`println` selection, and strict-mode behavior that should not add casts for Abseil's type-based formatting.

## Risks
The check must not rewrite calls when the integer return value is used. It also must avoid unnecessary casts in Abseil mode and choose `println` only when it safely consumes a trailing newline.

## Test/Build Signals
Passing requires all unused Abseil calls to become `std::print` or `std::println`, and return-value cases to remain untouched.
