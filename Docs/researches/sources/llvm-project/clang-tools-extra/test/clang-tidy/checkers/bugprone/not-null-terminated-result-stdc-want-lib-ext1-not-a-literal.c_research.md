# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-stdc-want-lib-ext1-not-a-literal.c

## Purpose
This C test verifies safe-function availability handling when `__STDC_WANT_LIB_EXT1__` is defined as a non-literal expression.

## Important APIs and Data Structures
The important APIs are `memcpy_s`, `strlen`, and `strncpy_s`. The feature macros are `__STDC_LIB_EXT1__` and `__STDC_WANT_LIB_EXT1__ ((unsigned)1)`.

## Control Flow
The file contains one partial `memcpy_s` from `strlen(src) - 1`. The checker should still diagnose the non-terminated result and produce a `strncpy_s` fix with an enlarged destination.

## Dependencies
It depends on the C fixture header and preprocessor interpretation of the Annex K opt-in macro.

## Integration Points
It integrates macro evaluation edge cases with the not-null-terminated-result check's safe-function path.

## Risks
A risk is treating only literal `1` as opt-in and thereby changing replacement strategy or availability assumptions.

## Test/Build Signals
Signals are the warning on `memcpy_s` and fixes that change `char dest[13]` to `[14]` and call `strncpy_s(dest, 14, ...)`.
