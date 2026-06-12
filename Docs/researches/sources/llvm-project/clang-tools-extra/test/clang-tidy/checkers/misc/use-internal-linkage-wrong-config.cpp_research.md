# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/use-internal-linkage-wrong-config.cpp

## Purpose
exercises diagnostics and fixes for declarations that can use internal linkage, covering functions, variables, types, modules, macros, and invalid configuration.

## Important APIs/Data Structures
- option `misc-use-internal-linkage.AnalyzeFunctions`
- option `misc-use-internal-linkage.AnalyzeVariables`
- option `misc-use-internal-linkage.AnalyzeTypes`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-use-internal-linkage`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-use-internal-linkage %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-use-internal-linkage`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `misc-use-internal-linkage.AnalyzeFunctions`, `misc-use-internal-linkage.AnalyzeVariables`, `misc-use-internal-linkage.AnalyzeTypes`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-use-internal-linkage` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Invalid-option tests are sensitive to exact configuration parser diagnostics.

## Test/Build Signals
- Source has 9 lines, 6 `RUN:` directives, 1 `CHECK` references, 0 includes, 0 macros, and 0 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: warning: the 'misc-use-internal-linkage' check will not perform any analysis because its 'AnalyzeFunctions', 'AnalyzeVariables', and 'Ana...
