# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unused-using-decls.cpp

## Purpose
exercises diagnostics for unused using declarations across headers, modules, errors, and C++17 forms.

## Important APIs/Data Structures
- declaration `A`
- declaration `B`
- declaration `C`
- declaration `D`
- declaration `G`
- declaration `H`
- declaration `I`
- declaration `L`
- macro `DEFINE_INT`
- macro `USING_FUNC`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unused-using-decls`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-unused-using-decls %t -- --fix-notes -- -fno-delayed-template-parsing -isystem %S/Inputs`.

## Dependencies
Includes: `"unused-using-decls.h"`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unused-using-decls`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unused-using-decls` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 239 lines, 1 `RUN:` directives, 13 `CHECK` references, 1 includes, 2 macros, and 71 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`, `-fix-notes`.
- Representative expected warning: :[[@LINE-1]]:10: warning: using decl 'A' is unused
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
- Diagnostic note ordering is part of the expected output.
