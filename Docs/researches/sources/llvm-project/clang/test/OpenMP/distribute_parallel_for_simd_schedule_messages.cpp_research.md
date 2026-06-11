# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_schedule_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_schedule_messages.cpp`
- Purpose: diagnostic coverage for `schedule(...)` on `distribute parallel for simd`.
- Important configuration: dual `-fopenmp` / `-fopenmp-simd` runs with `-verify`; no OpenMP-version split here, so it is checking a version-stable clause set.
- Important symbols: `tmain<T,S,N,ST>`, `foobool`, forward-declared `S1`, and `main`; template parameters are used to feed chunk expressions like `ST` and `N`.
- Coverage: missing `(` / `)`, empty clause, invalid kind names, invalid chunk placement (`auto,`, `runtime,3`), duplicate `schedule` clauses, non-positive chunk sizes, non-value references (`S`/`S1`), bad typed expressions (`argv[1]=2`), accepted `dynamic,1`, and accepted non-ICE runtime integer expressions.
- Integration role: checks both parser acceptance of schedule kind/modifier keywords and Sema rules for chunk expressions on the combined directive.
- Risks: the expected keyword list in diagnostics is exact and fragile; parser recovery cases are intentionally malformed enough to trigger secondary errors.
- Study notes: compare with `safelen`/`simdlen` tests here to see that `schedule` chunk values are integer expressions, not constant-expression-only clauses.
