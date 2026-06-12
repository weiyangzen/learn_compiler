# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/Inputs/macro-to-enum/modernize-macro-to-enum.h

## Purpose
provides grouped integral macros and expected fix markers for macro-to-enum header rewriting tests.

## Important APIs/Data Structures
- `MODERNIZE_MACRO_TO_ENUM_H`
- `GG_RED`
- `GG_GREEN`
- `GG_BLUE`
- `RR_RED`
- `RR_GREEN`
- `RR_BLUE`

## Control Flow
This fixture has no standalone runtime flow. It is parsed when an including clang-tidy test adds the `Inputs` directory to the include path, after which the declarations or macro groups in this file become AST or preprocessor material for the active check.

## Dependencies
Includes: `"modernize-macro-to-enum2.h"`.

## Integration Points
It integrates through clang-tidy test `RUN:` lines that pass `-I` or equivalent include search paths to `Inputs`; the file is not compiled or checked in isolation.

## Risks
- Changing declaration names, macro values, or emptiness can alter whether the parent test observes a user header, a system-like C header, or a modern C++ replacement.
- Adding host-dependent declarations would make the fixture less deterministic across build platforms.
- Macro grouping tests are sensitive to adjacency, conditional compilation, and comments around `#define` directives.

## Test/Build Signals
- Source has 26 lines, 1 includes, 7 macro definitions, and 0 extracted declarations.
- Primary validation comes from the parent lit/clang-tidy tests that include this fixture and compare diagnostics or fix-it output with `FileCheck`.
