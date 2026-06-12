# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/header-include-cycle.self.cpp

## Purpose
exercises cycle detection in user headers, self-inclusion handling, ignored-file filtering, and system-header suppression.

## Important APIs/Data Structures
- include "header-include-cycle.self.cpp"

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-header-include-cycle`. The test invokes `clang-tidy` directly so it can control temporary include trees, explicit check lists, configuration, or diagnostic output piping. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `not clang-tidy %s -checks='-*,misc-header-include-cycle'`.

## Dependencies
Includes: `"header-include-cycle.self.cpp"`.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-header-include-cycle`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-header-include-cycle` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.

## Test/Build Signals
- Source has 4 lines, 1 `RUN:` directives, 0 `CHECK` references, 1 includes, 0 macros, and 0 extracted declarations.
- Harness/mode signals: `clang-tidy`.
- Passing signal is a clean lit run of the file with the requested clang-tidy check and no unexpected diagnostics.
