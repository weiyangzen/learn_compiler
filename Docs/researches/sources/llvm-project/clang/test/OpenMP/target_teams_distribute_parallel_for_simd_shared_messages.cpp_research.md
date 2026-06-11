# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_shared_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_shared_messages.cpp`
Purpose: negative/positive semantic coverage for the `shared` clause on `target teams distribute parallel for simd`.

Important symbols/configuration: `S1` through `S5`, `a/b/c/d/f/z`, arrays `ba/ca/da`, threadprivate globals `h` and `A::x`, and reference `j` are selected to probe OpenMP data-sharing rules. `#pragma omp threadprivate(...)` annotations provide the note sites for later diagnostics.

Dependencies/integration role: exercises Clang’s OpenMP clause parser plus data-sharing classification. It checks missing parentheses, non-variable expressions, name lookup failures, valid sharing of scalars/arrays/class objects, namespace-qualified threadprivate references, and conflicts with `private`/`firstprivate`.

Risks/study notes: diagnostics here depend on subtle C++ object properties. `shared(e, g)` is accepted, while `shared(h, B::x)` is rejected because threadprivate/thread-local storage cannot be explicitly shared. The file is useful for understanding how OpenMP resolves references and namespace aliases during clause validation.
