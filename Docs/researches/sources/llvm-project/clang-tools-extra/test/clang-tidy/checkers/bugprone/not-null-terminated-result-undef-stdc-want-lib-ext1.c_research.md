# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-undef-stdc-want-lib-ext1.c

## Purpose
This C test checks that undefining `__STDC_WANT_LIB_EXT1__` after defining it does not prevent the checker from diagnosing an unsafe `memcpy_s` pattern.

## Important APIs and Data Structures
The important APIs are `memcpy_s`, `strlen`, and `strncpy_s`. The important preprocessor state is `__STDC_LIB_EXT1__` defined, `__STDC_WANT_LIB_EXT1__` defined, then undefined.

## Control Flow
The single function copies `strlen(src) - 1` bytes into a 13-byte array with `memcpy_s`. The expected fix grows the array and uses `strncpy_s` with a size of 14.

## Dependencies
It depends on the C fixture header and macro-state handling in the checker.

## Integration Points
It integrates preprocessor macro transitions with safe-function fix selection.

## Risks
The risk is stale macro-state assumptions causing inconsistent availability decisions when opt-in macros are undefined after headers are processed.

## Test/Build Signals
Signals are one expected warning and a fix that rewrites the declaration and call as specified.
