# Research: sources/llvm-project/clang/test/OpenMP/for_reduction_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_reduction_messages.cpp`
Purpose: negative semantic coverage for `#pragma omp for reduction(...)` parsing and type checking across OpenMP 4.5, 5.0, 5.2, and 6.0, under both full OpenMP and `-fopenmp-simd`.

Important symbols/configuration: the `RUN:` lines matrix versions, language modes, and `-verify` prefixes (`omp45`, `omp50`, `omp52`, `omp60`). `tmain<T>` and `main` duplicate most cases for template-instantiated and concrete types. Helper types `S1`..`S6`, globals `a`/`b`/`c`/`h`/`k`, threadprivate variables, references, const arrays, and overloaded operators are chosen to trigger specific diagnostics.

Dependencies: Clang’s `-verify` comment parser, OpenMP semantic analysis, C++ access control, overload resolution, const/reference rules, and `_OPENMP`-guarded version-specific behavior. `omp_default_mem_alloc` and `allocate(...)` fragments also exercise clause parsing interactions.

Integration role: this is a front-end regression suite for reduction clause parsing, reduction-identifier legality, type completeness, arithmetic/operator availability, shared/private/threadprivate requirements, duplicate-clause detection, and OpenMP-version deltas such as deprecation/removal of `-` reduction and `task` modifier handling.

Risks: diagnostics are intentionally brittle because they encode exact wording/counts and version splits. Small parser or semantic refactors can require mass `expected-error` updates. The file mixes many failure modes per pragma, so line movement can desynchronize note locations.

Study notes: track repeated categories: malformed syntax, invalid identifiers, invalid list items, data-sharing conflicts, const/threadprivate exclusions, and user-defined/operator-based reductions. The OpenMP 6.0 change where `-` is no longer listed as a built-in reduction identifier is one of the key spec-evolution assertions.
