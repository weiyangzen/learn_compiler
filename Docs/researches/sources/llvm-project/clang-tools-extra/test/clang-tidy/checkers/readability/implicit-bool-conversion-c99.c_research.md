# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/implicit-bool-conversion-c99.c

## Purpose
This test validates `readability-implicit-bool-conversion` in C99, C11, and C17 modes using native `_Bool` rather than C23 `bool`. It checks that legacy C boolean patterns still receive correct diagnostics and replacements.

## Important APIs/Data Structures
The file defines `true` and `false` macros, `returns_bool`, `returns_int`, and functions covering logical operators, comparisons, `_Bool` initialization from integer, bool-to-int conversion, bool arithmetic, and pointer-to-bool conversion.

## Control Flow
The test first exercises no-warning logical and comparison cases, then warning cases for `_Bool raw_bool = 1`, `int i = raw_bool`, `int i = b + 1`, and `_Bool b = p`.

## Dependencies
It depends on `%check_clang_tidy` and standard modes `-std=c99,c11,c17`. It uses local macros rather than `<stdbool.h>`.

## Integration Points
This integrates the checker with pre-C23 C parsing and fix-it spelling for boolean literals and null pointer comparisons.

## Risks
Fix-it generation must respect C mode syntax: casts use C-style casts, true/false may be macros, and pointer comparisons use `0` rather than C++ `nullptr`.

## Test/Build Signals
The single `RUN:` line tests three C standards. Expected warnings and fixes verify `_Bool` and pointer behavior.
