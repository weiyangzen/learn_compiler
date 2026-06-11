# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_messages.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_messages.cpp`
- Purpose: parser/semantic diagnostic coverage for the `collapse` clause on `target teams distribute parallel for`.
- Important symbols/configuration: templated `tmain<T,S,N,ST>()` and non-template `main()` mirror many malformed cases; helpers are `foo()`, `foobool()`, forward-declared `S1`, and template parameters `N/ST`.
- Dependencies: Clang `-verify` diagnostics, C++98/C++11 modes, and `-fopenmp`/`-fopenmp-simd` runs.
- Integration role: locks down errors for missing parentheses, empty expressions, non-ICE arguments, non-positive values, duplicate `collapse` clauses, type-name misuse, bad statement shape, and insufficient nested loops relative to the requested collapse depth.
- Risks: many tests assert exact wording and note counts, so diagnostic refactors can break them without behavioral changes. One case uses plain `#pragma omp distribute collapse (S)`, so the file mixes related directive coverage.
- Study notes: the file is useful for separating parse failures from semantic failures; the “expected N for loops” notes show where loop-nest validation happens after clause parsing.
