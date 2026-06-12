# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/misleading-bidirectional.cpp

## Purpose
exercises Unicode bidirectional-control diagnostics in comments, literals, macros, and generated fix-it paths.

## Important APIs/Data Structures
- declaration `func`
- declaration `all_fine`
- declaration `invalid_utf_8`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-misleading-bidirectional`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-misleading-bidirectional %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-misleading-bidirectional`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-misleading-bidirectional` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 40 lines, 1 `RUN:` directives, 5 `CHECK` references, 0 includes, 0 macros, and 3 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[#@LINE-1]]:3: warning: comment contains misleading bidirectional Unicode characters [misc-misleading-bidirectional]
