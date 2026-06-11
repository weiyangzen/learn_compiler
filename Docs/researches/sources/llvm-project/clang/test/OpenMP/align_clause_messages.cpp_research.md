# Research: sources/llvm-project/clang/test/OpenMP/align_clause_messages.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/align_clause_messages.cpp`
Purpose: negative diagnostic coverage for malformed or invalid `align(...)` clauses on `omp allocate`. Important cases include missing parentheses, empty expressions, non-constant expressions (`a`, `b`, `c+1`), duplicate `align`, non-power-of-two warnings, and wrong types (`double f`). Dependencies are OpenMP parser/Sema constant-expression evaluation and `-verify`. Risk/study note: template instantiation is included to ensure deferred checks re-fire after substitution.
