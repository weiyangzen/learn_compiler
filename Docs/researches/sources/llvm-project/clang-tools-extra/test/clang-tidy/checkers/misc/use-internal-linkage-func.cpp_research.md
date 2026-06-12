# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/use-internal-linkage-func.cpp

## Purpose
exercises diagnostics and fixes for declarations that can use internal linkage, covering functions, variables, types, modules, macros, and invalid configuration.

## Important APIs/Data Structures
- declaration `S`
- declaration `IgnoredStruct`
- declaration `size_t = decltype(sizeof(int))`
- declaration `func`
- declaration `func_template`
- declaration `func_cpp_inc`
- declaration `func_cpp_inc_return_ptr`
- declaration `func_cpp_inc_return_const_ptr`
- macro `NDS`
- macro `NNDS`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-use-internal-linkage`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-use-internal-linkage %t -- \`.

## Dependencies
Includes: `"func.h"`, `"func_cpp.inc"`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-use-internal-linkage`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`. Configuration integration covers `misc-use-internal-linkage.AnalyzeVariables`, `misc-use-internal-linkage.AnalyzeTypes`, `misc-use-internal-linkage.FixMode`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-use-internal-linkage` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 110 lines, 11 `RUN:` directives, 24 `CHECK` references, 2 includes, 2 macros, and 26 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:6: warning: function 'func' can be made static or moved into an anonymous namespace to enforce internal linkage
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
