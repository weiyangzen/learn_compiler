# Research: sources/llvm-project/clang/test/OpenMP/ordered_ast_print.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/ordered_ast_print.cpp`
- Purpose: AST-print regression for `ordered`, `ordered threads`, `ordered simd`, and version-dependent doacross syntax.
- Key configuration: runs under default OpenMP and `-fopenmp-version=52`, with PCH replay and `-fopenmp-simd`.
- Important symbols: template `tmain`, ordinary `main`, and ordered regions nested under `for`, `simd`, `for simd`, and `parallel for`; `_OPENMP` conditional switches `depend(...)` vs `doacross(...)`.
- Dependencies/integration: checks printer/serialization fidelity for OpenMP 5.1 vs 5.2 syntax changes.
- Risks/study notes: good study file for source spelling differences of ordered doacross constructs across OpenMP versions.
