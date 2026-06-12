# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-c-arrays-ignores-strings.cpp

## Purpose
exercises diagnostics for C-style arrays, option-controlled exemptions, string handling, and special `main` signatures.

## Important APIs/Data Structures
- declaration `takeCharArray`
- declaration `func`
- declaration `fun`
- option `modernize-avoid-c-arrays.AllowStringArrays`

## Control Flow
The lit harness executes the `RUN:` pipeline for `modernize-avoid-c-arrays`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++17 %s modernize-avoid-c-arrays %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `modernize-avoid-c-arrays`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `modernize-avoid-c-arrays.AllowStringArrays`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `modernize-avoid-c-arrays` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.

## Test/Build Signals
- Source has 22 lines, 2 `RUN:` directives, 8 `CHECK` references, 0 includes, 0 macros, and 3 extracted declarations.
- Harness/mode signals: `c++17`, `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:7: warning: do not declare C-style arrays, use 'std::array' instead [modernize-avoid-c-arrays]
