# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-memcpy-safe-other.c

## Purpose
This C test exercises miscellaneous and false-positive-suppression paths for `bugprone-not-null-terminated-result` with safe functions available.

## Important APIs and Data Structures
The important APIs are `memcpy`, `strlen`, `malloc`, and `strcpy`. It also uses `SRC_LENGTH` and `SRC` macros, variable-length arrays, string literals, known source arrays, and explicit post-copy terminator stores.

## Control Flow
The first section verifies safe patterns that should not diagnose: copying a complete source array, adding `dest[length] = '\0'`, allocating `strlen + 1`, and unknown or constant lengths. The second section checks special bad cases such as unknown destinations, VLA destinations, equal literal lengths, undersized allocations, and macro-sized arrays.

## Dependencies
It depends on the C fixture header and Annex K macro availability, although the expected fixes in this file mostly use ordinary `strcpy`.

## Integration Points
It integrates the checker's source-size reasoning, macro preservation, VLA handling, and allocation-size fix generation.

## Risks
The highest risk is false positives in the suppression cases, especially when a manual terminator write follows the copy. Macro fix-its also risk changing source formatting or semantics.

## Test/Build Signals
Signals are no warnings in the suppression block and exact diagnostics/fixes for the special cases, including `SRC_LENGTH + 1` and `malloc(length + 1)` rewrites.
