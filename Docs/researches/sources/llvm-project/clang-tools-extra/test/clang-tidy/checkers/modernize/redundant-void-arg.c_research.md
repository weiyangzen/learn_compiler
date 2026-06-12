# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/redundant-void-arg.c

## Purpose
This file tests the C-language behavior of `modernize-redundant-void-arg`. It verifies that the checker is silent for C99, C11, and C17, but active for C23-or-later where empty parameter lists have changed meaning.

## Important APIs/Data Structures
The fixtures include ordinary functions, function pointer declarations, typedefs, nested function-pointer return types, and variable declarations initialized with `NULL` or function names. The key syntax is `(void)` parameter lists in functions and function types.

## Control Flow
Three `clang-tidy | count 0` invocations assert no diagnostics before C23. A C23 `check_clang_tidy` run then expects warnings and fixes on direct functions, typedefs, nested function pointer declarations, definitions, and function pointer variables.

## Dependencies
The file includes `<stddef.h>` for `NULL`. It depends on clang-tidy's language-standard gating and the C parser's representation of function prototypes.

## Integration Points
It integrates the checker with C standard selection, function pointer type rewriting, typedef rewriting, and fix-it verification for nested declarators. It also documents that C23 is the only C mode where this modernization is intended.

## Risks
The largest risk is applying the C++ rule to older C modes, where `f()` and `f(void)` are not equivalent. Nested declarators are also fragile because removing `void` must preserve pointer grouping and whitespace.

## Test/Build Signals
The first three `RUN` lines must produce zero diagnostics under `-std=c99`, `-std=c11`, and `-std=c17`. The C23 run uses `CHECK-MESSAGES-C23` and `CHECK-FIXES-C23` to verify the expected rewrites.
