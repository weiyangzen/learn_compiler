# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_dist_schedule_messages.cpp

Source group: `group-005950-7596492ff16f`
Grouped report: `Docs/researches/groups/group-005950-7596492ff16f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_dist_schedule_messages.cpp`

This is a Clang `-verify` diagnostic test for malformed OpenMP `dist_schedule` clauses on `#pragma omp target teams distribute parallel for`. The two `// RUN:` lines exercise the same source under both `-fopenmp` and `-fopenmp-simd`, with `-Wuninitialized` enabled so semantic analysis runs in a realistic warning configuration.

Important visible symbols and structure:
- `foo()` is the loop body target for all pragma cases.
- `struct S1;` is an incomplete forward declaration used to trigger the "`does not refer to a value`" diagnostic.
- `tmain<T, N>(T argc)` duplicates the negative test matrix in a template context, then `main()` instantiates it for `int` and `char` to verify template-instantiation diagnostic paths.
- `argv`, `z`, and expressions like `argc > 0 ? argv[1] : argv[2]` and `argv[1]=2` are used to provoke type and parse failures for the optional chunk-size expression.
- `foobool` is present but unused in this file.

Dependencies and test mechanics:
- Relies on Clang test harness substitutions such as `%clang_cc1` and the `-verify` comment format (`expected-error`, `expected-note`, `expected-warning`).
- Targets OpenMP parser/sema handling for `dist_schedule`; no runtime/OpenMP library behavior is exercised.
- The tests check both syntax recovery (`expected '('`, `expected ')'`, extra tokens ignored) and semantic constraints (`static` required, integral/unscoped-enum chunk required, duplicate clause rejected).

Integration role:
- Acts as regression coverage for front-end diagnostics around `dist_schedule` on a combined target/teams/distribute/parallel-for directive.
- The duplication between `tmain` and `main` ensures diagnostics are stable both in normal code and after template instantiation.

Risks:
- Highly coupled to exact diagnostic wording and recovery behavior, so parser or diagnostic text changes can break the test without changing language semantics.
- Coverage is negative-only; this file does not validate accepted `dist_schedule(static[, chunk])` forms.
- Some declarations are intentionally incomplete or unused, which is normal for compiler tests but can obscure the core intent on a first read.

Study notes:
- From the visible cases, this directive form only accepts `dist_schedule(static)` or `dist_schedule(static, <integral-expr>)`.
- Non-value names (`S1`), pointer-typed expressions (`argv[...]`), malformed assignments, missing parentheses, and repeated `dist_schedule` clauses are all expected failures here.
- The template instantiation notes at the final `return` are part of the expected output surface, not incidental comments.
