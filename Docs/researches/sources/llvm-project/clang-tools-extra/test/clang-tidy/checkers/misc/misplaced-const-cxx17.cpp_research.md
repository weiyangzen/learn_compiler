# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/misplaced-const-cxx17.cpp

## Purpose
exercises detection and rewriting of `const` qualifiers that bind to the pointer rather than the intended pointee.

## Important APIs/Data Structures
- declaration `S`
- declaration `main`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-misplaced-const`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++17-or-later -expect-clang-tidy-error %s misc-misplaced-const %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-misplaced-const`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-misplaced-const` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.

## Test/Build Signals
- Source has 16 lines, 1 `RUN:` directives, 1 `CHECK` references, 0 includes, 0 macros, and 2 extracted declarations.
- Harness/mode signals: `c++17-or-later`, `%check_clang_tidy`, `clang-tidy`.
- Passing signal is a clean lit run of the file with the requested clang-tidy check and no unexpected diagnostics.
