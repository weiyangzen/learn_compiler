# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_messages.cpp

Source group: `group-005955-d6f6a34018fa`
Grouped report: `Docs/researches/groups/group-005955-d6f6a34018fa_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_messages.cpp`
Purpose: negative-semantic test for `#pragma omp target teams distribute parallel for schedule(...)` parsing and diagnostics under both `-fopenmp` and `-fopenmp-simd`, with `-verify` enforcing exact error/warning text.

Important symbols/configuration:
- `// RUN:` lines invoke `%clang_cc1 -verify` with OpenMP enabled and `-Wuninitialized`.
- `foobool(int)` supplies non-constant / boolean schedule chunk expressions.
- `template <class T, typename S, int N, int ST> T tmain(...)` drives template-instantiation-dependent diagnostics, especially for non-positive chunk sizes via `N`/`ST`.
- Forward-declared `struct S1` and template parameter `S` are used to trigger “does not refer to a value” errors.

Dependencies:
- Depends on Clang’s `-verify` comment protocol (`expected-error`, `expected-warning`, `expected-note`).
- Exercises OpenMP clause parsing/semantic analysis for `schedule` kinds, chunk expressions, duplicate clauses, and malformed pragma syntax.

Integration role:
- Guards frontend diagnostics for combined `target teams distribute parallel for` schedule clauses.
- Covers both direct and template-instantiated paths, which helps prevent regressions in dependent-expression handling.

Risks:
- Diagnostic text is intentionally brittle; wording changes in parser/Sema will break the test.
- Some cases stack multiple expected diagnostics on a single pragma, so parser recovery changes may shift counts/locations.
- The `-fopenmp-simd` run implies this diagnostic surface must stay aligned across OpenMP modes.

Study notes:
- Validates missing `(`, empty clause, unknown schedule kind, missing `)`, illegal chunk on `runtime`, non-positive chunk sizes, duplicate `schedule` clauses, non-value names, and wrong expression types.
- Includes one malformed directive where parsing fails badly enough that Clang diagnoses the following statement as “must be a for loop,” testing recovery, not just clause checking.
