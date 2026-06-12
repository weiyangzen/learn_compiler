# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/use-internal-linkage.c

## Purpose
exercises diagnostics and fixes for declarations that can use internal linkage, covering functions, variables, types, modules, macros, and invalid configuration.

## Important APIs/Data Structures
- declaration `func`
- declaration `func_header`
- declaration `func_extern`
- declaration `func_static`
- declaration `main`
- include "func.h"
- include "var.h"
- option `misc-use-internal-linkage.FixMode`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-use-internal-linkage`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-use-internal-linkage %t -- -- -I%S/Inputs/use-internal-linkage`.

## Dependencies
Includes: `"func.h"`, `"var.h"`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-use-internal-linkage`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`. Configuration integration covers `misc-use-internal-linkage.FixMode`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-use-internal-linkage` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 34 lines, 3 `RUN:` directives, 6 `CHECK` references, 2 includes, 0 macros, and 5 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:6: warning: function 'func' can be made static to enforce internal linkage
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
