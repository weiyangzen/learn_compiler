# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/no-recursion.cpp

## Purpose
exercises call-graph recursion detection, including direct recursion, mutual recursion, templates, lambdas, virtual calls, and ignored cases.

## Important APIs/Data Structures
- declaration `recursion_through_destructor`
- declaration `external`
- declaration `no_recursion`
- declaration `maybe_no_recursion`
- declaration `endless_recursion`
- declaration `external_oracle`
- declaration `another_external_oracle`
- declaration `maybe_endless_recursion`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-no-recursion`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-no-recursion %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-no-recursion`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-NOTES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-no-recursion` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 180 lines, 1 `RUN:` directives, 49 `CHECK` references, 0 includes, 0 macros, and 26 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-4]]:6: warning: function 'endless_recursion' is within a recursive call chain [misc-no-recursion]
- Diagnostic note ordering is part of the expected output.
