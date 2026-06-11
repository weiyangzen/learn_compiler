# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_messages.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_messages.cpp`
- Purpose: parser/semantic diagnostics test for `proc_bind(...)` on `distribute parallel for`, with version-sensitive expectations for OpenMP 5.0 vs 5.1.
- Important symbols: template `tmain<T,S,N>` and non-template `main()` each exercise the same clause forms so behavior is checked both during generic parsing and ordinary instantiation-free compilation.
- Coverage: missing parentheses, empty clause, unmatched parentheses, duplicate `proc_bind` clauses, invalid identifier `x`, and accepted forms `master`, `close`, `spread`. OpenMP 5.1 adds `primary`, reflected in alternate `omp51-error` wording.
- Dependencies/configuration: `RUN:` lines intentionally split `-verify=expected,omp50` and `-verify=expected,omp51`, plus `-fopenmp-simd`, to lock down standard-version-specific diagnostics.
- Integration role: ensures Clang’s clause parser and OpenMP version gating stay aligned with spec evolution, especially the accepted keyword set for `proc_bind`.
- Risks: fragile to diagnostic text and spec terminology changes; if internal normalization from `master` to `primary` changes, several expectations would move together.
- Study notes: compare this with the codegen companion: this file proves accepted spellings and duplicate-clause rejection, while the other file proves the accepted spellings lower to distinct runtime bind modes.
