# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/static-assert.cpp

## Purpose
exercises conversion of runtime assertions or assert-like macros into compile-time `static_assert` where possible.

## Important APIs/Data Structures
- declaration `A`
- declaration `B`
- declaration `__SIZE_TYPE__ size_t`
- declaration `abort`
- declaration `print`
- declaration `referenceMember`
- declaration `referenceVariable`
- declaration `referenceConstexprVariable`
- macro `assert`
- macro `ZERO_MACRO`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-static-assert`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++11,c++14 -check-suffixes=,CXX11 %s misc-static-assert %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-static-assert`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-FIXES`, `CHECK-MESSAGES`, `CHECK-FIXES-CXX11`, `CHECK-FIXES-CXX17`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-static-assert` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 191 lines, 2 `RUN:` directives, 46 `CHECK` references, 0 includes, 7 macros, and 14 extracted declarations.
- Harness/mode signals: `c++11`, `c++17-or-later`, `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:3: warning: found assert() that could be replaced by static_assert() [misc-static-assert]
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
