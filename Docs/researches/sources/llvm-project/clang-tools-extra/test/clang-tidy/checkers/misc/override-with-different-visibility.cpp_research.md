# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/override-with-different-visibility.cpp

## Purpose
exercises diagnostics for virtual overrides that change access visibility relative to the base declaration.

## Important APIs/Data Structures
- declaration `A`
- declaration `B`
- declaration `C`
- declaration `D`
- declaration `Base1`
- declaration `Base2`
- declaration `B1`
- declaration `B2`
- include <test-system-header.h>
- option `misc-override-with-different-visibility.CheckDestructors`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-override-with-different-visibility`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `%check_clang_tidy %s misc-override-with-different-visibility %t -- -config="{CheckOptions: {misc-override-with-different-visibility.CheckDestructors: true,misc-override-with-different-visibility.CheckOperators: true}}" -- -I %S/Inputs/override-with-different-visibility`.

## Dependencies
Includes: `<test-system-header.h>`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-override-with-different-visibility`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `misc-override-with-different-visibility.CheckDestructors`, `misc-override-with-different-visibility.CheckOperators`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-override-with-different-visibility` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.

## Test/Build Signals
- Source has 290 lines, 1 `RUN:` directives, 61 `CHECK` references, 1 includes, 0 macros, and 35 extracted declarations.
- Harness/mode signals: `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:8: warning: visibility of function 'prot_foo1' is changed from protected in class 'A' to public [misc-override-with-differen...
- Diagnostic note ordering is part of the expected output.
