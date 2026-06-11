# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_misc_messages.c

Source group: `group-005953-b9c32038d380`
Grouped report: `Docs/researches/groups/group-005953-b9c32038d380_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_misc_messages.c`
Purpose: negative Sema/parser coverage for `#pragma omp target teams distribute parallel for` in C, run under both `-fopenmp` and `-fopenmp-simd` with `-verify`. It checks malformed standalone directives, non-`for` following statements, clause parsing, loop-shape validation, and region control-flow restrictions.

Important symbols/configuration: `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, and `test_loop_messages`; `extern int foo(void)` is used to make `collapse(4)` cover nested loops with a real body. Key clauses covered are `collapse`, `private`, `lastprivate`, and `firstprivate`, including conflicts like loop variables being implicitly private and thus invalid as `firstprivate`.

Dependencies/integration role: this is a Clang `verify` test for OpenMP directive parsing/semantic analysis, especially label visibility, banned `return` from OpenMP regions, clause argument parsing, and loop iteration variable typing. Risks are mostly diagnostic brittleness: the file depends on exact recovery behavior and exact line-relative diagnostics, especially around malformed `collapse(...)` forms and nested loop-count notes. Study note: the file is useful as a compact map of which failures are parser errors, which are OpenMP semantic errors, and which degrade to “extra tokens ignored” warnings.
