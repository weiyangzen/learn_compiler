# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/override-with-different-visibility-ignore.cpp

## Purpose
exercises diagnostics for virtual overrides that change access visibility relative to the base declaration.

## Important APIs/Data Structures
- declaration `IgnoreAlways`
- declaration `IgnoreSelected`
- declaration `Test1`
- declaration `Test2`
- declaration `IgnoreFunctions`
- declaration `IgnoreFunctionsTest`
- declaration `f`
- declaration `ignored_f`
- option `misc-override-with-different-visibility.IgnoredFunctions`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-override-with-different-visibility`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-override-with-different-visibility %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-override-with-different-visibility`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `misc-override-with-different-visibility.IgnoredFunctions`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-override-with-different-visibility` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 61 lines, 2 `RUN:` directives, 4 `CHECK` references, 0 includes, 0 macros, and 10 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:8: warning: visibility of function 'f'
- Diagnostic note ordering is part of the expected output.
