# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_dist_schedule_messages.cpp

Source group: `group-006009-797604dd8d40`
Grouped report: `Docs/researches/groups/group-006009-797604dd8d40_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_dist_schedule_messages.cpp`
Purpose: negative parser/sema coverage for `dist_schedule` on `#pragma omp teams distribute simd`, exercised under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `// RUN:` uses `-verify` to match inline `expected-error`/`expected-warning` comments.
- `tmain<T, N>` and `main` duplicate the same bad clause shapes in template and non-template contexts, so the test also checks instantiation-time diagnostics.
- `struct S1;` is intentionally incomplete for “does not refer to a value” failures.
- `argv[1]`, `argv[2]`, `z`, and `argc` drive type-checking of the optional chunk expression.

Dependencies and integration role:
- Depends on Clang’s OpenMP pragma parser, semantic analysis, and `-verify` diagnostic harness.
- Validates that `dist_schedule` only accepts the `static` kind here, rejects duplicates, and enforces an integral/unscoped-enum chunk expression.

Risks:
- Parser-recovery tests are brittle: several cases rely on exact wording like “expected `)`” plus follow-on warnings about ignored extra tokens.
- Template and non-template copies must stay in sync or coverage drifts.

Study notes:
- The allowed form visible here is effectively `dist_schedule(static[, chunk])`.
- Covered failures: missing parentheses, missing `static`, missing chunk expression, non-value names (`S1`), non-integral chunk expressions (`char *`), assignment expressions with bad resulting type, and duplicate `dist_schedule` clauses.
