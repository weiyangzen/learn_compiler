# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unused-using-decls-cxx17.cpp

## Purpose
exercises diagnostics for unused using declarations across headers, modules, errors, and C++17 forms.

## Important APIs/Data Structures
- declaration `ns::Bar`
- declaration `ns::Foo`
- declaration `ns::Unused`
- declaration `Foo`
- declaration `Bar`
- declaration `f`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unused-using-decls`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++17-or-later %s misc-unused-using-decls %t -- --fix-notes -- -fno-delayed-template-parsing`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unused-using-decls`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unused-using-decls` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 31 lines, 1 `RUN:` directives, 2 `CHECK` references, 0 includes, 0 macros, and 6 extracted declarations.
- Harness/mode signals: `c++17-or-later`, `%check_clang_tidy`, `-fix-notes`.
- Representative expected warning: :[[@LINE-1]]:11: warning: using decl 'Unused' is unused
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
