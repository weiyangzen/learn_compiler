# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_dist_schedule_messages.cpp

Source group: `group-006001-a2192d94cbc3`
Grouped report: `Docs/researches/groups/group-006001-a2192d94cbc3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_dist_schedule_messages.cpp`
- Purpose: negative parser/semantic test for `dist_schedule` on the combined `#pragma omp target` + `teams distribute parallel for simd` directive.
- Configuration: two `RUN:` lines execute `%clang_cc1 -verify` under both `-fopenmp` and `-fopenmp-simd`, so the same diagnostics must hold in full OpenMP and simd-only modes.
- Important symbols: `foo()` is the loop body sink; forward-declared `S1` and template `tmain<T, N>` let the test trigger both ordinary and template-instantiation diagnostics; `argv`/`z` provide bad chunk expressions.
- Covered diagnostics: missing `(`, empty clause, missing `static`, missing chunk expression, extra trailing tokens, non-integral chunk expressions (`char *`), duplicate `dist_schedule`, use of a type name instead of a value (`S1`), and malformed expressions such as `argv[1]=2`.
- Dependencies/integration: this is tightly coupled to Clang’s OpenMP pragma parser and semantic checks for clause uniqueness/type checking on a target-offload-capable combined directive.
- Risks/study notes: highly brittle to diagnostic wording and parser recovery behavior. The template call in `main()` is useful because it proves diagnostics also survive instantiation, not just direct parsing.
