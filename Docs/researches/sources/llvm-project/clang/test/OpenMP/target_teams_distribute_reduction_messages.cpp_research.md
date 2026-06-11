# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_reduction_messages.cpp

Source group: `group-005964-899cb87091d6`
Grouped report: `Docs/researches/groups/group-005964-899cb87091d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_reduction_messages.cpp`
- Purpose: negative/diagnostic coverage for `#pragma omp target teams distribute reduction(...)` parsing and semantic analysis across OpenMP 4.5, 5.1, 5.2, and 6.0, in both `-fopenmp` and `-fopenmp-simd` modes and under multiple C++ language modes.
- Important configuration: the `// RUN:` matrix drives `-verify` against version-specific prefixes like `omp45`, `omp51`, `omp52`, `omp60`; this file is designed to lock down message text and version-dependent behavior, including the OpenMP 5.2 deprecation of `-` reduction and OpenMP 6.0 rejection text for `-` as a built-in identifier.
- Important symbols: helper declarations for allocator handles, dummy functions `foo`, `foobool`, template `tmain`, and many crafted types (`S1`..`S6`) that trigger distinct reduction failures: incomplete type, const-qualified objects, private `operator+`, inaccessible constructors, invalid arithmetic type for `min/max`, failed assignment, and threadprivate exclusions.
- Dependencies/integration: depends on Clang test harness features `%clang_cc1`, `-verify`, and inline `expected-error`/`expected-warning`/`expected-note` comments. It exercises OpenMP clause parsing, semantic checks, overload resolution, access control, template instantiation diagnostics, and newer clauses like `uses_allocators`/`allocate`.
- Risks covered: malformed syntax, wrong reduction identifiers, non-lvalue/conditional expressions in reduction lists, shared/static/threadprivate misuse, duplicate reduction items, references not denoting the same object across threads, invalid operator support, and version-specific acceptance of modifiers like `task`.
- Study notes: `tmain<int>` and `tmain<float>` intentionally duplicate most cases so diagnostics are checked both in dependent and non-dependent contexts. The file is mostly a semantic regression net: if wording or clause legality changes in SemaOpenMP, many expectations here will need synchronized updates.
