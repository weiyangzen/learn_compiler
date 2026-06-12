# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unused-alias-decls.cpp

## Purpose
exercises diagnostics for unused alias declarations and typedef-like aliases.

## Important APIs/Data Structures
- declaration `C`
- declaration `f`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unused-alias-decls`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-unused-alias-decls %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unused-alias-decls`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unused-alias-decls` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 13 lines, 1 `RUN:` directives, 2 `CHECK` references, 0 includes, 0 macros, and 2 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:11: warning: namespace alias decl 'unused_alias' is unused
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
