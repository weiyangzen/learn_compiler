# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unconventional-assign-operator.cpp

## Purpose
exercises assignment-operator signature diagnostics across language modes and special member forms.

## Important APIs/Data Structures
- declaration `Good`
- declaration `AlsoGood`
- declaration `BadReturnType`
- declaration `BadReturnType2`
- declaration `BadArgument`
- declaration `BadModifier`
- declaration `Deleted`
- declaration `Private`
- include <utility>

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unconventional-assign-operator`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-unconventional-assign-operator %t -- -- -fno-delayed-template-parsing`.

## Dependencies
Includes: `<utility>`.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unconventional-assign-operator`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unconventional-assign-operator` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.

## Test/Build Signals
- Source has 177 lines, 1 `RUN:` directives, 14 `CHECK` references, 1 includes, 0 macros, and 27 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:3: warning: operator=() should return 'BadReturnType&' [misc-unconventional-assign-operator]
