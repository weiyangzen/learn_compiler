# Research: sources/llvm-project/clang/test/OpenMP/unroll_messages.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_messages.cpp`
Purpose: semantic diagnostics test for invalid OpenMP `unroll` usage. Important coverage includes non-loop statements after `#pragma omp unroll`, malformed `partial(...)` clause syntax, non-ICE and non-positive factors, repeated/mutually-exclusive `full` vs `partial` clauses, non-constant full-unroll trip counts, nesting with `for`/`tile`, template instantiation diagnostics, and the GH139267 crash regression. Dependencies/integration: OpenMP parser/sema, template instantiation diagnostics, and recovery behavior under `-verify`. Risk/study note: many checks are precise wording/location tests, so diagnostic text churn can cause noise.
