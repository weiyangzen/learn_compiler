# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-memcpy-before-safe.c

## Purpose
This test verifies `bugprone-not-null-terminated-result` when the option asks for safe functions but Annex K safe functions are unavailable because `__STDC_LIB_EXT1__` is not defined before the header state is considered.

## Important APIs and Data Structures
The important APIs are `memcpy`, `strlen`, `strcpy`, and `strncpy`. The file defines `__STDC_WANT_LIB_EXT1__` only after including the fixture and intentionally leaves `__STDC_LIB_EXT1__` absent.

## Control Flow
The cases cover destination array growth and source-length classification. Full-source copies are rewritten to `strcpy`, while partial-source copies become `strncpy` followed by an explicit null terminator assignment.

## Dependencies
It depends on `not-null-terminated-result-c.h` and on the checker option spelling used in the RUN-line config.

## Integration Points
It integrates option handling, feature-macro detection, and C fix-it selection for environments without safe-library availability.

## Risks
A key risk is choosing unavailable `_s` functions when the macros do not make them available. Another risk is omitting the explicit terminator in partial-copy fixes.

## Test/Build Signals
Signals are warnings on each bad `memcpy`, no warnings on good replacements, and fixes that use classic C functions rather than Annex K `_s` variants.
