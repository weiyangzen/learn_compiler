# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/non-private-member-variables-in-classes.cpp

## Purpose
exercises diagnostics for class members whose visibility is less restrictive than the check policy allows.

## Important APIs/Data Structures
- declaration `S0`
- declaration `S1`
- declaration `C`
- declaration `S1Implicit`
- declaration `S1ImplicitAndStatic`
- declaration `S2`
- declaration `S3`
- declaration `U0`
- macro `FIELD`
- option `misc-non-private-member-variables-in-classes.IgnorePublicMemberVariables`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-non-private-member-variables-in-classes`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -check-suffixes=PUBLIC,NONPRIVATE,PROTECTED %s misc-non-private-member-variables-in-classes %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-non-private-member-variables-in-classes`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES-PUBLIC`, `CHECK-MESSAGES-PROTECTED`, `CHECK-MESSAGES-NONPRIVATE`. Configuration integration covers `misc-non-private-member-variables-in-classes.IgnorePublicMemberVariables`, `misc-non-private-member-variables-in-classes.IgnoreClassesWithAllMemberVariablesBeingPublic`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-non-private-member-variables-in-classes` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 398 lines, 6 `RUN:` directives, 31 `CHECK` references, 0 includes, 1 macros, and 72 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Passing signal is a clean lit run of the file with the requested clang-tidy check and no unexpected diagnostics.
