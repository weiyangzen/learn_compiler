# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/misleading-identifier.cpp

## Purpose
exercises detection of visually confusable or mixed-script identifiers.

## Important APIs/Data Structures
- declaration `printf`
- declaration `main`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-misleading-identifier`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-misleading-identifier %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-misleading-identifier`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-misleading-identifier` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 16 lines, 1 `RUN:` directives, 3 `CHECK` references, 0 includes, 0 macros, and 2 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[#@LINE+1]]:1: warning: identifier has right-to-left codepoints [misc-misleading-identifier]
