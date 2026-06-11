# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_num_teams_messages.cpp

Source group: `group-005968-91a16b1e7661`
Grouped report: `Docs/researches/groups/group-005968-91a16b1e7661_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_num_teams_messages.cpp`
- Purpose: clause-focused semantic test for `num_teams(...)` on the combined construct in both template-dependent and concrete contexts.
- Important configuration: two `// RUN:` lines cover `-fopenmp` and `-fopenmp-simd` with `-verify`.
- Important symbols: `tmain<T,C>` checks dependent constant/value handling, duplicate clauses, type checking, and positivity constraints; `main()` mirrors the same cases for ordinary `int`; `S1` is used to test type-name misuse.
- Dependencies: Clang OpenMP semantic analysis plus C++ template instantiation diagnostics.
- Integration role: ensures `num_teams` requires a single strictly positive integral expression, rejects non-values and non-integral expressions, and diagnoses duplicate clause presence on one directive.
- Risks: duplicated template/non-template coverage is useful but repetitive; diagnostic text around dependent expressions may change if template instantiation reporting shifts.
- Study notes: the template path is the interesting part here because it proves delayed semantic checking still produces the intended user-facing errors and instantiation notes.
