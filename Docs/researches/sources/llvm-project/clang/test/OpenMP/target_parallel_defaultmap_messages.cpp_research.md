# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_defaultmap_messages.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_defaultmap_messages.cpp`
- Purpose: diagnostics coverage for `defaultmap(...)` on `target parallel`, across OpenMP 4.5, 5.0, 5.1, and 5.2.
- Important symbols/configuration: dual copies of the same cases in template `tmain` and non-template `main`; version-specific verify prefixes (`omp45`, `omp5`, `omp51`, `omp52`, `omp5x`); data categories exercised are `scalar`, `aggregate`, `pointer`, and `all` plus map-type modifiers like `present`.
- Dependencies: driven by parser/sema plus OpenMP version rules; test fixtures `Bar`, `Baz`, globals `g`, `arr`, `bar`, `baz`, `bazPtr`, and a VLA are used to trigger category-specific explicit-mapping diagnostics.
- Integration role: pins down both syntax evolution and semantic propagation of `defaultmap(none:...)` through nested `target`/`parallel` constructs, including template instantiation diagnostics.
- Risks/study notes: intentionally repetitive so template and non-template paths stay aligned; useful for studying how Clang classifies variables into pointer/scalar/aggregate buckets and how those rules changed from 4.5 to 5.2.
