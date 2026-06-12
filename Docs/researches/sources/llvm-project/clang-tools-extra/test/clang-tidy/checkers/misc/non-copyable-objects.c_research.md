# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/non-copyable-objects.c

## Purpose
exercises diagnostics for copying C or C++ objects that represent non-copyable runtime resources.

## Important APIs/Data Structures
- declaration `S`
- declaration `FILE`
- declaration `struct FILE {} FILE`
- declaration `struct pthread_cond_t {} pthread_cond_t`
- declaration `int pthread_mutex_t`
- declaration `g`
- declaration `h`
- declaration `i`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-non-copyable-objects`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-non-copyable-objects %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-non-copyable-objects`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-non-copyable-objects` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.

## Test/Build Signals
- Source has 44 lines, 1 `RUN:` directives, 11 `CHECK` references, 0 includes, 0 macros, and 9 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE+1]]:13: warning: 'f' declared as type 'FILE', which is unsafe to copy; did you mean 'FILE *'? [misc-non-copyable-objects]
