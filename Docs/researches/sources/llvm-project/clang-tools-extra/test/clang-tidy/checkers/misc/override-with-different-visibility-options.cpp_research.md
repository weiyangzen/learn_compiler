# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/override-with-different-visibility-options.cpp

## Purpose
exercises diagnostics for virtual overrides that change access visibility relative to the base declaration.

## Important APIs/Data Structures
- declaration `A`
- declaration `B`
- declaration `f1`
- declaration `f2`
- declaration `operator`
- declaration `double`
- declaration `operator double(`
- option `misc-override-with-different-visibility.CheckDestructors`
- option `misc-override-with-different-visibility.CheckOperators`
- option `misc-override-with-different-visibility.DisallowedVisibilityChange`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-override-with-different-visibility`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -check-suffixes=DTORS,WIDENING,NARROWING %s misc-override-with-different-visibility %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-override-with-different-visibility`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES-WIDENING`, `CHECK-MESSAGES-NARROWING`, `CHECK-MESSAGES-DTORS`, `CHECK-MESSAGES-OPS`. Configuration integration covers `misc-override-with-different-visibility.CheckDestructors`, `misc-override-with-different-visibility.CheckOperators`, `misc-override-with-different-visibility.DisallowedVisibilityChange`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-override-with-different-visibility` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 76 lines, 8 `RUN:` directives, 14 `CHECK` references, 0 includes, 0 macros, and 7 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Passing signal is a clean lit run of the file with the requested clang-tidy check and no unexpected diagnostics.
- Diagnostic note ordering is part of the expected output.
