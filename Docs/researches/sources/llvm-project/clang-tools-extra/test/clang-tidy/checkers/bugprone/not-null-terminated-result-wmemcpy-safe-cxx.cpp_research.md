# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-wmemcpy-safe-cxx.cpp

## Purpose
This C++ test validates `bugprone-not-null-terminated-result` for wide-character copy functions when safe wide-copy functions are available.

## Important APIs and Data Structures
Important APIs are `wmemcpy`, `wmemcpy_s`, `wcslen`, `wcscpy_s`, and `wcsncpy_s`. Destination storage is fixed `wchar_t` arrays and pointer parameters.

## Control Flow
The file is organized like the narrow memcpy safe tests: destination and length cases for `wmemcpy`, then destination and length cases for `wmemcpy_s`. Full-source copies become `wcscpy_s`; partial copies become `wcsncpy_s`; known arrays are enlarged.

## Dependencies
It depends on the C++ fixture header, C++11-or-later mode, and Annex K macro definitions.

## Integration Points
It integrates wide-character safe-copy fix-its with the not-null-terminated-result checker.

## Risks
Risks include using narrow replacement functions, wrong element counts, or missing safe-overload differences in C++ declarations.

## Test/Build Signals
Signals are warnings on bad wide copies and `CHECK-FIXES` showing destination growth plus `wcscpy_s` or `wcsncpy_s` replacements.
