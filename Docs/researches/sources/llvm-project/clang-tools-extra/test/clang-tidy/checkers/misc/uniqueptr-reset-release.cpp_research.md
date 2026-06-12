# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/uniqueptr-reset-release.cpp

## Purpose
exercises detection of `unique_ptr::reset(ptr.release())` patterns that can be replaced with move assignment.

## Important APIs/Data Structures
- declaration `Foo`
- declaration `Bar`
- declaration `OtherDeleter`
- declaration `FooFunc = void (*)(Foo *)`
- declaration `BarFunc = void (*)(Bar *)`
- declaration `Create`
- declaration `f`
- declaration `negatives`
- include <memory>

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-uniqueptr-reset-release`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-uniqueptr-reset-release %t`.

## Dependencies
Includes: `<memory>`.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-uniqueptr-reset-release`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-FIXES`, `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-uniqueptr-reset-release` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 58 lines, 1 `RUN:` directives, 15 `CHECK` references, 1 includes, 0 macros, and 8 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:5: warning: prefer 'unique_ptr<>' assignment over 'release' and 'reset' [misc-uniqueptr-reset-release]
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
