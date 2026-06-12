# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/Inputs/macro-to-enum/modernize-macro-to-enum3.h

## Purpose
provides additional included macro definitions for macro-to-enum grouping and include-order cases.

## Important APIs/Data Structures
- `GG3_RED`
- `GG3_GREEN`
- `GG3_BLUE`
- `RR3_RED`
- `RR3_GREEN`
- `RR3_BLUE`

## Control Flow
This fixture has no standalone runtime flow. It is parsed when an including clang-tidy test adds the `Inputs` directory to the include path, after which the declarations or macro groups in this file become AST or preprocessor material for the active check.

## Dependencies
It has no local `#include` dependencies.

## Integration Points
It integrates through clang-tidy test `RUN:` lines that pass `-I` or equivalent include search paths to `Inputs`; the file is not compiled or checked in isolation.

## Risks
- Changing declaration names, macro values, or emptiness can alter whether the parent test observes a user header, a system-like C header, or a modern C++ replacement.
- Adding host-dependent declarations would make the fixture less deterministic across build platforms.
- Macro grouping tests are sensitive to adjacency, conditional compilation, and comments around `#define` directives.

## Test/Build Signals
- Source has 29 lines, 0 includes, 6 macro definitions, and 0 extracted declarations.
- Primary validation comes from the parent lit/clang-tidy tests that include this fixture and compare diagnostics or fix-it output with `FileCheck`.
