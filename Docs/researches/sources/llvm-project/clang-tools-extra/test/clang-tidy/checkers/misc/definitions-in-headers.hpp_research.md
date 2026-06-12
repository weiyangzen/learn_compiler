# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/definitions-in-headers.hpp

## Purpose
exercises diagnostics and fixes for non-inline definitions that appear in headers where they can violate one-definition-rule expectations.

## Important APIs/Data Structures
- declaration `CA`
- declaration `CAA`
- declaration `CAB`
- declaration `CB`
- declaration `CCA`
- declaration `CCB`
- declaration `CC`
- declaration `CD`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-definitions-in-headers`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy %s misc-definitions-in-headers %t -- --fix-notes`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-definitions-in-headers`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-definitions-in-headers` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 207 lines, 1 `RUN:` directives, 25 `CHECK` references, 0 includes, 0 macros, and 27 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`, `-fix-notes`.
- Representative expected warning: :[[@LINE-1]]:5: warning: function 'f' defined in a header file; function definitions in header files can lead to ODR violations [misc-def...
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
- Diagnostic note ordering is part of the expected output.
