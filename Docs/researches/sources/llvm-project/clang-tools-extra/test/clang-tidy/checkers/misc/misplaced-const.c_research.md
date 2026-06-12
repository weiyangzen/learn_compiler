# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/misplaced-const.c

## Purpose
exercises detection and rewriting of `const` qualifiers that bind to the pointer rather than the intended pointee.

## Important APIs/Data Structures
- declaration `S`
- declaration `int plain_i`
- declaration `int *ip`
- declaration `const int *cip`
- declaration `void (*func_ptr)(void)`
- declaration `void`
- declaration `func`
- declaration `func2`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-misplaced-const`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-misplaced-const %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-misplaced-const`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-misplaced-const` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 46 lines, 1 `RUN:` directives, 5 `CHECK` references, 0 includes, 0 macros, and 9 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:12: warning: 'i3' declared with a const-qualified typedef; results in the type being 'int *const' instead of 'const int *'
