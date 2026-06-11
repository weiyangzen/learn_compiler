# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_default_messages.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_default_messages.cpp`
Purpose: diagnostics test for `default(...)` on `distribute parallel for`, including OpenMP 5.0 vs 5.1 behavior.

Important symbols/configuration:
- `RUN:` matrix toggles `-fopenmp-version=50` and `-DOMP51`.
- File-scope globals `x` and anonymous-namespace `y` are used to test explicit data-sharing under 5.1 `default(firstprivate|private)`.
- `tmain<T,N>` plus `main` cover templated and non-templated contexts.

Dependencies/integration role:
- Verifies accepted `default` kinds (`none`, `shared`, and under 5.1 also `private`, `firstprivate`).
- Checks duplicate `default` rejection and enforcement that `default(none)` requires explicit data-sharing for `argc`.
- Nested `#pragma omp parallel default(none)` cases verify interaction with enclosing regions.

Risks:
- Version-gated expectations are brittle if Clang’s OpenMP version policy changes.
- Shared diagnostics between target/teams/distribute-parallel-for scopes can shift note counts.

Study notes:
- The test is about data-sharing semantics, not runtime behavior.
- Under `OMP51`, globals touched inside `default(firstprivate/private)` still require explicit attributes in this context.
