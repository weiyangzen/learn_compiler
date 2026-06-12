# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/throw-by-value-catch-by-reference-options.cpp

## Purpose
exercises exception diagnostics for throwing by value and catching by reference, including option-controlled warning sets.

## Important APIs/Data Structures
- declaration `LargeTrivial`
- declaration `SmallTrivial`
- declaration `NonTrivial`
- declaration `testLargeTrivial`
- declaration `testSmallTrivial`
- declaration `testNonTrivial`
- declaration `testCheckThrowTemporaries`
- option `misc-throw-by-value-catch-by-reference.WarnOnLargeObject`
- option `misc-throw-by-value-catch-by-reference.MaxSize`
- option `misc-throw-by-value-catch-by-reference.CheckThrowTemporaries`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-throw-by-value-catch-by-reference`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-throw-by-value-catch-by-reference %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-throw-by-value-catch-by-reference`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `misc-throw-by-value-catch-by-reference.WarnOnLargeObject`, `misc-throw-by-value-catch-by-reference.MaxSize`, `misc-throw-by-value-catch-by-reference.CheckThrowTemporaries`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-throw-by-value-catch-by-reference` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 51 lines, 6 `RUN:` directives, 2 `CHECK` references, 0 includes, 0 macros, and 7 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:12: warning: catch handler catches by value; should catch by reference instead [misc-throw-by-value-catch-by-reference]
