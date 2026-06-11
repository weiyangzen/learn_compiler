# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_dist_schedule_messages.cpp

Source group: `group-005966-8fbc2a391cef`
Grouped report: `Docs/researches/groups/group-005966-8fbc2a391cef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_dist_schedule_messages.cpp`
- Purpose: negative parser/sema test for `dist_schedule` on `#pragma omp target teams distribute simd`, run in both full OpenMP and `-fopenmp-simd` modes with `-verify`.
- Important coverage: missing `(`, empty clause, missing `static`, missing chunk expression, extra trailing tokens, duplicate `dist_schedule`, non-value use of forward-declared `S1`, and non-integral chunk expressions such as `char *`.
- Key symbols: `foo()` as loop body, forward declaration `struct S1`, and templated `tmain<T, N>` plus `main()` to exercise both dependent and non-dependent contexts; final calls instantiate `tmain<int, 5>` and `tmain<char, 1>`.
- Dependencies/integration: relies on Clang `-verify` comments and OpenMP clause parsing/semantic checks; template instantiation notes ensure diagnostics survive delayed semantic analysis.
- Risks: highly coupled to exact diagnostic text and parser recovery behavior, especially “extra tokens” and parenthesis-matching notes.
- Study note: visible semantics here imply `dist_schedule` only accepts `static` and an optional integral/unscoped-enum chunk expression on this directive.
