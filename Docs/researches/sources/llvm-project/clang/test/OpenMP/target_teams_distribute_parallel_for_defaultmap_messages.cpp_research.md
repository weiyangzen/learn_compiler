# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_defaultmap_messages.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_defaultmap_messages.cpp`
- Purpose: versioned diagnostic test for `defaultmap` clause grammar and accepted keywords.
- Important symbols/configuration: duplicated template `tmain<T,S,N,ST>()` and `main()` cases; verify prefixes split expectations across 4.5, 5.0, 5.1, and 5.2.
- Dependencies: Clang `-verify`, OpenMP version flags, and the clause keyword sets visible in the RUN lines (`omp45`, `omp5`, `omp51`, `omp52`, `omp5x`).
- Integration role: confirms parsing and version gating for mapping kinds (`alloc/from/to/tofrom/firstprivate/none/default/present`) and categories (`scalar/aggregate/pointer/all`), including malformed missing-`:` forms.
- Risks: highly coupled to exact accepted keyword lists per version; the template and non-template halves must stay in sync manually.
- Study notes: the clearest progression is 4.5’s much narrower grammar, 5.0’s broader mapping kinds, and 5.2 adding `all` as a category.
