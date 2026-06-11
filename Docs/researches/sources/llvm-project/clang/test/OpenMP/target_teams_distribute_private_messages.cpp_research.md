# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_messages.cpp`
Purpose: negative semantic coverage for `private(...)` on `#pragma omp target teams distribute`, with extra clause-interaction checks for `allocate(...)`.

Important symbols/configuration: local declarations of `omp_*_alloc` handles exist solely to exercise allocator-related diagnostics. `S1` through `S5`, `a/b/c/d/f`, arrays `ba/ca/da`, static member `S2::S2s`, and threadprivate `h` probe incomplete-type, constness, predetermined-sharing, constructor accessibility, and threadprivate rules.

Dependencies/integration role: checks parser failures for malformed `private(...)` and `allocate(...)`, semantic rejection of non-variables and incomplete types, const/private incompatibilities, requirement that allocators named in `allocate` also appear in `uses_allocators`, warning on thread-trait allocator use, and conflicts with `firstprivate`.

Risks/study notes: this file mixes two independent validation layers: data-sharing legality and allocator-clause cross-checking. The distinction between “const-qualified variable without mutable fields cannot be private” and “const-qualified variable cannot be private” is intentional and tied to object shape, so wording stability matters.
