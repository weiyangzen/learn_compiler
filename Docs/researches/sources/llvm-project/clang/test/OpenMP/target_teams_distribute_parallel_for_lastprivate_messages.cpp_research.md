# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_lastprivate_messages.cpp

Source group: `group-005952-3c5e30969205`
Grouped report: `Docs/researches/groups/group-005952-3c5e30969205_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_lastprivate_messages.cpp`
Purpose: parser and semantic diagnostics test for `lastprivate` on `target teams distribute parallel for`, including OpenMP 4.0/4.5 vs 5.1 behavior and `-fopenmp-simd` parity.

Important symbols/configuration:
- `RUN:` matrix uses `-verify` prefixes `expected`, `le45`, and `omp51`.
- Test fixtures include incomplete type `S1`, mutable/const/shared cases in `S2`, inaccessible assignment/constructors in `S3`/`S4`/`S5`/`S6`, `threadprivate(h)`, allocator handles plus `#pragma omp requires dynamic_allocators`, and template `foomain<I,C>()`.
- The file exercises malformed clause syntax, non-variable expressions, incomplete types, const-qualified objects/arrays, static data members, threadprivate variables, `private`/`firstprivate` conflicts, allocator warnings, and version-gated `map`+`lastprivate` incompatibility.

Dependencies/integration role:
- Depends on Clang OpenMP parser diagnostics, Sema data-sharing analysis, C++ accessibility/constness checks, and version-specific rule selection.
- The template instantiation path ensures diagnostics still fire correctly after dependent types become concrete.

Risks:
- Diagnostic wording and note attachment are part of the test surface, so even harmless message edits can break it.
- Several checks rely on subtle C++ rules, especially “const-qualified variable without mutable fields” vs allowed mutable member cases.
- Some lines intentionally combine multiple failures; changing diagnostic ordering may cause churn.

Study notes:
- `lastprivate(conditional: ...)` is treated as invalid here, so this file is useful for understanding unsupported modifier parsing on this directive.
- The `bar(S4 a[2])` case shows array variables can still trigger constructor accessibility issues through implicit privatization/copy semantics.
