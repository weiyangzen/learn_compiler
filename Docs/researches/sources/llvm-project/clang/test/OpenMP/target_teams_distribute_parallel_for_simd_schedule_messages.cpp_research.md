# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_schedule_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_schedule_messages.cpp`
Purpose: negative parser/sema coverage for the `schedule` clause on `#pragma omp target teams distribute parallel for simd`, exercised under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: `foo()` is filler; `foobool(int)` supplies non-constant/boolean expressions; `struct S1` and template parameters `T/S/N/ST` are used to provoke lookup and value-category failures inside `tmain`. The `// expected-error`, `// expected-warning`, and `// expected-note` annotations are the test oracle.

Dependencies/integration role: depends on Clang’s `-verify` diagnostic matcher and OpenMP directive parsing/semantic analysis. It checks malformed syntax, invalid schedule kinds, duplicate `schedule` clauses, chunk-expression typing, positivity checks, and template-instantiation notes in both templated and non-templated contexts.

Risks/study notes: this file is intentionally brittle to diagnostic wording. It also captures directive-specific behavior such as `runtime`/`auto` form restrictions, acceptance of valid chunk expressions, and the fact that malformed pragmas can degrade into “statement must be a for loop” errors after parse recovery.
