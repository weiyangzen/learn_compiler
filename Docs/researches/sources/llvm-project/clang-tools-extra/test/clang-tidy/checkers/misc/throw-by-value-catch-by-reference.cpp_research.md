# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/throw-by-value-catch-by-reference.cpp

## Purpose
exercises exception diagnostics for throwing by value and catching by reference, including option-controlled warning sets.

## Important APIs/Data Structures
- declaration `logic_error`
- declaration `TrivialType`
- declaration `S`
- declaration `logic_error *logic_ptr`
- declaration `logic_ptr logic_double_typedef`
- declaration `logic_error &fine`
- declaration `CreateException`
- declaration `testThrowFunc`
- include <utility>

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-throw-by-value-catch-by-reference`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-throw-by-value-catch-by-reference %t -- -- -fcxx-exceptions`.

## Dependencies
Includes: `<utility>`.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-throw-by-value-catch-by-reference`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-throw-by-value-catch-by-reference` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.

## Test/Build Signals
- Source has 150 lines, 1 `RUN:` directives, 12 `CHECK` references, 1 includes, 0 macros, and 24 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:9: warning: throw expression throws a pointer; it should throw a non-pointer value instead [misc-throw-by-value-catch-by-ref...
