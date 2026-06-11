# Research: sources/llvm-project/clang/test/OpenMP/nothing_ast_print.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nothing_ast_print.cpp`
- Purpose: AST-print regression for `#pragma omp nothing` used as the controlled statement of an `if`.
- Important symbols/config: `foo()` returns immediately; `main` places `#pragma omp nothing` before `foo();`. `PRINT` checks that output is the same structured `if (...) foo();` regardless of OpenMP enablement.
- Dependencies/integration/risk: depends on AST printer eliding `nothing` as semantically empty. Small but important for preserving source-like unparsing.
