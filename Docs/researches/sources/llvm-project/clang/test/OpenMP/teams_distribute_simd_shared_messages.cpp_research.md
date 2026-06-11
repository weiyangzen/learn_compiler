# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_shared_messages.cpp

Source group: `group-006012-47c974ceee24`
Grouped report: `Docs/researches/groups/group-006012-47c974ceee24_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_shared_messages.cpp`
Purpose: negative/semantic coverage for the `shared(...)` clause on `#pragma omp teams distribute simd`.

Important symbols/configuration: only two `// RUN:` lines, since no version-specific behavior is encoded. `main()` drives all cases. Fixture types `S1`..`S5`, globals/constants, arrays, references, and `threadprivate` variables `h` and `B::x` are used to validate permitted and forbidden shared items. Tested failures include missing parentheses, empty/malformed variable lists, expressions instead of variables, incomplete type `S1`, threadprivate/thread-local exclusions, and conflicts with `private(i)` / `firstprivate(i)`. Positive cases include scalars, arrays, and object variables such as `e`, `g`, `z`, `ba`, `ca`, `da`.

Dependencies: depends on Clang OpenMP data-sharing analysis, variable-list parsing, incomplete-type checking, and conflict detection between data-sharing clauses.

Integration role: targeted regression test for `shared` clause diagnostics on this combined directive, ensuring consistency with other OpenMP constructs’ data-sharing semantics.

Risks: this file is narrower than the reduction test and omits template coverage, so it mainly protects direct semantic checks. Because success cases are silent, a parser that accepts too much but diagnoses too little elsewhere may still pass unless a specific expected error disappears.

Study notes: the important semantic boundary is “variable name” versus arbitrary expression. Also note that `shared(j)` is accepted even though `j` is a reference, while `shared(argv[1])` is rejected because array indexing is not a variable name in this context.
