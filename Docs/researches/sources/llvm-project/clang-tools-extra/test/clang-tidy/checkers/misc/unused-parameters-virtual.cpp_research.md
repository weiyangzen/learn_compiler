# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/unused-parameters-virtual.cpp

## Purpose
exercises unused-parameter diagnostics and fixes across C, C++, macros, virtual methods, strict mode, and invalid parameter lists.

## Important APIs/Data Structures
- declaration `Base`
- declaration `Derived`
- declaration `f`
- declaration `f2`
- option `misc-unused-parameters.IgnoreVirtual`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-unused-parameters`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-unused-parameters %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-unused-parameters`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`. Configuration integration covers `misc-unused-parameters.IgnoreVirtual`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-unused-parameters` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 21 lines, 2 `RUN:` directives, 2 `CHECK` references, 0 includes, 0 macros, and 4 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:13: warning: parameter 'foo' is unused [misc-unused-parameters]
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
