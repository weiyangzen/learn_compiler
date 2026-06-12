# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/implicit-bool-conversion.c

## Purpose
This is the main C23 test for `readability-implicit-bool-conversion`. It validates bool-to-scalar and scalar-to-bool diagnostics, C-style fix-its, literal spelling, macro exclusions, return rewrites, logical operations, and compact formatting preservation.

## Important APIs/Data Structures
The file declares typed sink functions such as `functionTakingBool`, `functionTakingInt`, and `functionTakingFloat`, uses `BoolAlias`, pointer variables, bool literals, integer and floating literals, and helper `returns_bool`. It covers arithmetic, comparisons, assignments, returns, macro bodies, and nested logical expressions.

## Control Flow
Sections progress from conversions from bool, to conversions to bool, to ignored cases, return statements, and regression cases. Control constructs include conditional operators, macro expansions, logical operators, and return statements with and without parentheses.

## Dependencies
It depends on `%check_clang_tidy`, C23-or-later mode, `<stddef.h>`, and an alternate `UseUpperCaseLiteralSuffix` run.

## Integration Points
This file is the central C-mode integration test for the checker. It documents C replacement style: C casts, `0`/`nullptr`-free null checks, `true`/`false`, and suffix casing.

## Risks
Regression risks include rewriting inside macros, adding excessive parentheses, choosing C++ syntax in C code, mishandling conditional-expression conditions, and incorrectly warning on comparison or logical results.

## Test/Build Signals
Two `RUN:` lines validate normal and uppercase literal suffix modes. `CHECK-MESSAGES`, `CHECK-FIXES`, and `CHECK-FIXES-UPPER-CASE` define expected behavior.
