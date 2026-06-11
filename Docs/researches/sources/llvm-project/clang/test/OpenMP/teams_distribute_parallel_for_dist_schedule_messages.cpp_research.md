# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_dist_schedule_messages.cpp

Source group: `group-005993-a139a9f4647e`
Grouped report: `Docs/researches/groups/group-005993-a139a9f4647e_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_dist_schedule_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp teams distribute parallel for dist_schedule(...)`, verified under both `-fopenmp` and `-fopenmp-simd` with `-verify`.
- Important symbols: `foo()` is the loop body sink; `tmain<T, N>` and `main` duplicate the same bad clauses in template and non-template contexts; forward-declared `struct S1` is used to force “does not refer to a value” diagnostics.
- Configuration coverage: malformed clause spelling and syntax (`dist_schedule` without `(`, empty clause, missing `)`, missing chunk expression), wrong modifier (`argc` instead of `static`), duplicate `dist_schedule` clauses, non-integral chunk expressions (`char *`), incomplete/non-value operands, and assignment expressions inside the clause.
- Dependencies: Clang’s `-verify` comment checker; OpenMP pragma parsing/semantic analysis; template instantiation diagnostics via `tmain<int,5>` and `tmain<char,1>`.
- Integration role: protects the front end’s clause parsing and error recovery for OpenMP combined target/teams/distribute/parallel-for directives, including behavior after parse failures (`extra tokens ... are ignored`).
- Risks/study notes: duplicated template and non-template cases are intentional because diagnostics can differ before vs. after instantiation; `expected-error2`/`expected-error3` markers indicate multiple driver modes or diagnostic ordering sensitivity, so this file is brittle to wording changes in parser/sema.
