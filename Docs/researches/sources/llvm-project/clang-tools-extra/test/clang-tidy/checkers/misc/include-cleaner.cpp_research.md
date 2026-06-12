# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/include-cleaner.cpp

## Purpose
exercises include-cleaner diagnostics for unused includes, missing direct includes, symbol references, and configuration validation.

## Important APIs/Data Structures
- include "bar.h"
- include "foo.h"
- include <vector.h>

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-include-cleaner`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-include-cleaner %t -- -- -I%S/Inputs -isystem%S/Inputs/system`.

## Dependencies
Includes: `"bar.h"`, `"foo.h"`, `<vector.h>`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-include-cleaner`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-FIXES`, `CHECK-MESSAGES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-include-cleaner` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 18 lines, 1 `RUN:` directives, 9 `CHECK` references, 3 includes, 0 macros, and 0 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:1: warning: included header foo.h is not used directly [misc-include-cleaner]
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
