# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-bind-permissive-parameter-list.cpp

## Purpose
exercises rewriting `std::bind` and `boost::bind` call sites to lambdas while preserving captures, references, placeholders, and overload behavior.

## Important APIs/Data Structures
- declaration `bind_rt`
- declaration `__res`
- declaration `function`
- declaration `placeholder`
- declaration `type = decltype(_S_test<_ArgTypes...>(0))`
- declaration `ref`
- declaration `add`
- declaration `declval`
- option `modernize-avoid-bind.PermissiveParameterList`

## Control Flow
The lit harness executes the `RUN:` pipeline for `modernize-avoid-bind`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++14-or-later %s modernize-avoid-bind %t -- \`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `modernize-avoid-bind`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`. Configuration integration covers `modernize-avoid-bind.PermissiveParameterList`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `modernize-avoid-bind` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 59 lines, 3 `RUN:` directives, 4 `CHECK` references, 0 includes, 0 macros, and 11 extracted declarations.
- Harness/mode signals: `c++14-or-later`, `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:14: warning: prefer a lambda to std::bind [modernize-avoid-bind]
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
