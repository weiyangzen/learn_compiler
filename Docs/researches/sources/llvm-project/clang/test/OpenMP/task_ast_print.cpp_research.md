# Research: sources/llvm-project/clang/test/OpenMP/task_ast_print.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_ast_print.cpp`
- **Purpose:** AST-printing and AST-dump regression suite for OpenMP task-related clauses, including task reductions, dependence iterators, affinity, detach, threadprivate, and OpenMP 6.0 `transparent`/`threadset`.
- **Important symbols/config:** templates `S7`, `S8`, `S<T>`, and `tmain` stress canonical printed forms across dependent contexts; `CHECK` verifies normalized pragma output, `CHECK60` covers OpenMP 6.0 constructs, and `DUMP` checks capture semantics for implicit firstprivate handling.
- **Dependencies/integration:** runs under `-ast-print`, `-ast-dump`, PCH replay, both `-fopenmp` and `-fopenmp-simd`, with `OMP60` gating newer syntax.
- **Risks/study notes:** this file is about front-end representation fidelity, not runtime lowering; it is especially useful when changing clause canonicalization, template substitution printing, or capture analysis.
