# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_thread_limit_messages.cpp

Source group: `group-006012-47c974ceee24`
Grouped report: `Docs/researches/groups/group-006012-47c974ceee24_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_thread_limit_messages.cpp`
Purpose: same `thread_limit(...)` diagnostic coverage as the previous file, but for `#pragma omp teams distribute` rather than `teams distribute simd`.

Important symbols/configuration: `tmain<T, C>()` and `main()` repeat the same acceptance/rejection matrix: valid constant `C`, invalid type-name `T`, parse failures, duplicate clauses, pointer/double type rejections, negative-value rejection, and acceptance of arithmetic integral expressions. The expected “extra tokens” warning text differs because the directive name is `teams distribute`, not `teams distribute simd`.

Dependencies: same OpenMP numeric-clause validator and C++ type checking as the SIMD variant, but tied to the non-SIMD combined construct’s parser path and wording.

Integration role: ensures `thread_limit` semantics are consistent across related combined directives while still checking directive-specific parser recovery and diagnostic strings.

Risks: near-duplication with the SIMD file means maintenance churn when diagnostics change. Differences are subtle enough that accidental divergence between constructs may be missed unless both files stay aligned.

Study notes: this file is useful for comparing directive-specific behavior. Most semantic expectations are identical to the SIMD variant; the primary value is coverage of a distinct pragma spelling and its diagnostic wording.
