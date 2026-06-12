# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unused-invalid-parameter.cpp

## Purpose
exercises unused-parameter diagnostics and fixes across C, C++, macros, virtual methods, strict mode, and invalid parameter lists.

## Important APIs/Data Structures
- declaration `func`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unused-parameters`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -fix-errors %s misc-unused-parameters %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unused-parameters`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unused-parameters` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 11 lines, 1 `RUN:` directives, 1 `CHECK` references, 0 includes, 0 macros, and 1 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Passing signal is a clean lit run of the file with the requested clang-tidy check and no unexpected diagnostics.
