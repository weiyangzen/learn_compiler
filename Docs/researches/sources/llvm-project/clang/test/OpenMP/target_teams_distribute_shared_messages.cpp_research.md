# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_shared_messages.cpp

Source group: `group-005964-899cb87091d6`
Grouped report: `Docs/researches/groups/group-005964-899cb87091d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_shared_messages.cpp`
- Purpose: diagnostic test for the `shared(...)` clause on `target teams distribute`, focused on syntax errors and data-sharing legality.
- Important configuration: only two `// RUN:` lines, one for `-fopenmp` and one for `-fopenmp-simd`, both using plain `-verify`; unlike the reduction test, there is no version split here.
- Important symbols: simple type set `S1`..`S5`, globals `a`, `b`, `ba`, `c`, `ca`, `f`, threadprivate variables `h` and `A::x`/`B::x`, plus locals `i` and reference `j`. These provide operands for accepted and rejected `shared` list items.
- Dependencies/integration: relies on Clang’s OpenMP semantic rules for `shared` list formation and interaction with prior clauses such as `private(i)` and `firstprivate(i)`. This also checks namespace aliasing via `using A::x`.
- Risks covered: missing parentheses, empty lists, trailing commas, non-variable expressions, type names used as values, array element expressions, threadprivate/thread-local misuse, and contradictory data-sharing attributes (`private` or `firstprivate` later marked `shared`).
- Study notes: this file is narrower than the reduction test and is mostly about data-sharing classification, not operator/type capability. The repeated valid/invalid `shared(i)` and `shared(j)` cases after prior pragmas show that clause legality depends on the current directive context, not just variable kind.
