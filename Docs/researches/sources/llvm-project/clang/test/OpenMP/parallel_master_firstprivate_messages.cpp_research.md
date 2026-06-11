# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_firstprivate_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_firstprivate_messages.cpp`
- Purpose: Sema diagnostics for `firstprivate` on `parallel master`.
- Important symbols: classes `S1`-`S6`, `threadprivate` globals `h`/`A::x`, helper `xxx`, template `foomain`, and `main`.
- Configuration: `-verify`, `-Wuninitialized`, both modes.
- Dependencies/integration: validates clause syntax, incomplete types, copy-constructor accessibility, rejection of `threadprivate` items, allowance for arrays/statics/scalars, and prohibition of unrelated clauses like `linear`/`safelen` on this directive.
- Risks: constructor accessibility and clause-compatibility diagnostics can shift with shared Sema refactors.
- Study notes: compared with taskloop-simd `firstprivate`, this file is narrower because there is no associated loop-variable linearity conflict to test.
