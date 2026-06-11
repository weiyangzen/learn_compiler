# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_shared_messages.cpp

Source group: `group-005955-d6f6a34018fa`
Grouped report: `Docs/researches/groups/group-005955-d6f6a34018fa_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_shared_messages.cpp`
Purpose: diagnostic test for `shared(...)` on `target teams distribute parallel for`, focusing on syntactic validity, allowed variable forms, and interactions with threadprivate/private/firstprivate state.

Important symbols/configuration:
- `// RUN:` lines again use `%clang_cc1 -verify` under `-fopenmp` and `-fopenmp-simd`.
- Types `S2`/`S3`/`S4`/`S5` and globals `a`, `b`, `ba`, `c`, `ca`, `f` provide a mix of const objects, arrays, externs, and class types.
- `S3 h` and `A::x` are marked `#pragma omp threadprivate(...)`; `B::x` re-exports the latter via `using`.
- `int &j = i;` checks reference variables in `shared`.

Dependencies:
- Relies on OpenMP data-sharing semantics in Clang Sema.
- Uses `expected-note` on `threadprivate`, `private`, and `firstprivate` origins to verify cross-clause conflict reporting.

Integration role:
- Serves as a regression suite for legality checks on `shared` lists within a combined target/teams/distribute/parallel-for directive.
- Verifies that accepted forms include scalars, arrays, const globals, and class objects where permitted.

Risks:
- Coverage is diagnostic-heavy and sensitive to exact note attachment points.
- The test assumes specific conflict precedence, e.g. `private(i), shared(i)` and `firstprivate(i), shared(i)`.
- It does not validate runtime behavior; only compile-time acceptance/rejection is covered.

Study notes:
- Rejected forms include missing parentheses, empty lists, non-variable expressions, array subscripts, and type names like `S1`.
- Explicitly checks that threadprivate/thread-local variables cannot be listed as `shared`.
- Shows that `shared(i)` and `shared(j)` are accepted in simple cases, including a reference alias.
