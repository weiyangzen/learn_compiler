# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_private_messages.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_private_messages.cpp`
- Purpose: Sema/parse coverage for `private(...)` on `#pragma omp target teams distribute parallel for simd`, using `-verify` under both full OpenMP and `-fopenmp-simd`.
- Important symbols/config: `omp_allocator_handle_t` plus the standard allocator handles support malformed `allocate(...)`/`uses_allocators(...)` cases; fixture types `S1`-`S5`, globals `a`-`h`, and `#pragma omp threadprivate(h)` create incomplete-type, constness, constructor-access, static-shared, and threadprivate test cases.
- Dependencies: Clang OpenMP clause parser, Sema data-sharing analysis, constructor accessibility checks, threadprivate tracking, and allocator-trait diagnostics.
- Integration role: Locks down exact diagnostics for bad syntax (`private` without parens, empty lists, expressions instead of variables), illegal privatization targets (`const`, forward-declared, static shared, threadprivate), and clause conflicts (`firstprivate(i), private(i)`).
- Risks: Highly brittle to wording changes in diagnostics/notes and to OpenMP semantic rule changes. Some positive cases are implicit only (`shared(i)`, `private(j)`, `reduction(+:i)`, nested usage), so behavior beyond “no diagnostic” is not validated.
- Study notes: `private(j)` shows reference variables are accepted as list items; `private(e, g)` specifically exercises implicit copy construction via inaccessible constructors; `allocate(omp_thread_mem_alloc: ba)` warns that thread-trait allocators are unspecified on this composite target directive.
