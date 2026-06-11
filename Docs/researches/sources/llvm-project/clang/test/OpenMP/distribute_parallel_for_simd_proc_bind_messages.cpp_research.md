# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_proc_bind_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_proc_bind_messages.cpp`
- Purpose: diagnostic regression test for `proc_bind` on `#pragma omp distribute parallel for simd`, under both `-fopenmp` and `-fopenmp-simd`, with OpenMP 5.0 vs 5.1 behavior split.
- Important configuration: `// RUN:` lines drive `clang_cc1 -verify` with prefixes `omp50` and `omp51`; 5.1 newly allows `primary`, while 5.0 only accepts `master`, `close`, `spread`.
- Important symbols: `tmain<T,S,N>` and `main` duplicate the same cases in template and non-template contexts; `foo()` is only loop body filler.
- Coverage: missing `(`, empty clause, missing `)`, invalid identifier `x`, duplicate `proc_bind` clauses, and accepted cases `proc_bind(master)` / `proc_bind(spread)`.
- Integration role: exercises parser plus clause semantic validation on a combined `target` + `teams` + `distribute parallel for simd` stack, including interaction with an enclosing `parallel proc_bind(close)`.
- Risks/study notes: highly brittle to exact diagnostic wording and version-gated accepted keywords; template duplication is deliberate because OpenMP diagnostics sometimes differ in dependent contexts.
