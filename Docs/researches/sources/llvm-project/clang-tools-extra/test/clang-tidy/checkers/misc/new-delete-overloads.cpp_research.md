# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/new-delete-overloads.cpp

## Purpose
exercises consistency diagnostics for class-specific allocation and deallocation overload sets.

## Important APIs/Data Structures
- declaration `S`
- declaration `U`
- declaration `Z`
- declaration `A`
- declaration `B`
- declaration `C`
- declaration `D`
- declaration `E`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-new-delete-overloads`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-new-delete-overloads %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-new-delete-overloads`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-new-delete-overloads` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 72 lines, 1 `RUN:` directives, 7 `CHECK` references, 0 includes, 0 macros, and 15 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE+1]]:9: warning: declaration of 'operator new' has no matching declaration of 'operator delete' at the same scope [misc-new-delet...
