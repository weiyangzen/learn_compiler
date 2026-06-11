# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_map_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_map_messages.cpp`
Purpose: diagnostic coverage for `#pragma omp target parallel for map(...)` parsing and semantic checks across OpenMP 4.5, 5.0, 5.1, and 5.2, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: `tmain<T, I>` and `main` mirror each other to exercise template-dependent and concrete cases; helper types `S1`..`S5`, globals `a/b/ba/c/ca/f/h`, and aliases like `from`, `to`, `tofrom`, `always` probe incomplete types, const objects, threadprivate state, array sections, duplicate mappings, and modifier syntax. Version-tagged expectations (`lt50`, `ge50`, `lt51`, `ge51`, `omp52`) encode spec drift, especially addressable-lvalue rules and accepted modifiers.

Dependencies/integration role: depends on Clang’s `-verify` comment checking and OpenMP front-end diagnostics, not runtime behavior. It is part of the parser/sema regression suite for map clause handling on combined target/parallel/for directives.

Risks/study notes: high sensitivity to wording and version-specific behavior; several tests intentionally distinguish pre-5.0 duplicate/section mapping diagnostics from newer behavior. The file is useful as a catalog of accepted map forms, forbidden map types (`delete`, `release` here), modifier grammar, and interactions with threadprivate, references, array sections, and incomplete types.
