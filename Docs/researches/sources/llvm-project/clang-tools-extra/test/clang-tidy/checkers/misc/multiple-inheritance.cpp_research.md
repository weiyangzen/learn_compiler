# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/multiple-inheritance.cpp

## Purpose
exercises class hierarchy diagnostics for multiple inheritance while distinguishing public interfaces, implementation bases, and allowed patterns.

## Important APIs/Data Structures
- declaration `Base_A`
- declaration `Base_B`
- declaration `Base_A_child`
- declaration `Interface_A`
- declaration `Interface_B`
- declaration `Interface_C`
- declaration `Interface_A_with_member`
- declaration `Interface_with_A_Parent`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-multiple-inheritance`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-multiple-inheritance %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-multiple-inheritance`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-NEXT`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-multiple-inheritance` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 185 lines, 1 `RUN:` directives, 14 `CHECK` references, 0 includes, 0 macros, and 71 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: [[@LINE+2]]:1: warning: inheriting multiple classes that aren't pure virtual is discouraged [misc-multiple-inheritance]
