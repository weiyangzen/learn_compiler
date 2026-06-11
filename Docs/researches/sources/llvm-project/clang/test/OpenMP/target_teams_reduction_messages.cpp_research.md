# Research: sources/llvm-project/clang/test/OpenMP/target_teams_reduction_messages.cpp

Source group: `group-005976-3684bba96d6f`
Grouped report: `Docs/researches/groups/group-005976-3684bba96d6f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_reduction_messages.cpp`
- Purpose: exhaustive reduction-clause Sema coverage for `target teams`, with OpenMP-version-specific behavior, operator validity, user-defined/operator overload constraints, const/reference/threadprivate restrictions, and allocator interactions.
- Important symbols/configuration: extensive `// RUN:` matrix spans versions `45/51/52/60`, C++98/C++11, and `-fopenmp`/`-fopenmp-simd`; `#pragma omp requires dynamic_allocators`; classes `S2`..`S6` model private operators, copy/assignment constraints, arithmetic vs non-arithmetic types, and overloaded conversions; diagnostic groups capture deprecation of `-` reductions in 5.2 and rejection in 6.0.
- Dependencies: depends on OpenMP reduction semantics, C++ overload resolution/access control, const/reference identity rules across threads, threadprivate detection, nested parallel contexts, and allocator traits.
- Integration role: this is the primary semantic stress test for `reduction` on `target teams`; it covers both parser shape and deep semantic legality, including nested directives and task-modifier rejection on this construct.
- Risks: very brittle due to versioned expectations and C++ diagnostic text; multiple errors per line make it sensitive to overload-resolution or access-control wording changes.
- Study notes: key themes are operator-set evolution (`-` deprecated then rejected), “same object in all threads” failures for references/private data, and the distinction between arithmetic-only `min/max` and operator-based reductions on user types.
