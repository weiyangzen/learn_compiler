# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_reduction_messages.cpp

Source group: `group-006012-47c974ceee24`
Grouped report: `Docs/researches/groups/group-006012-47c974ceee24_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_reduction_messages.cpp`
Purpose: negative/diagnostic coverage for `#pragma omp teams distribute simd reduction(...)` parsing and semantic checks across OpenMP 4.5, 5.1, 5.2, and 6.0, with both `-fopenmp` and `-fopenmp-simd`, plus C++98/C++11 modes.

Important symbols/configuration: extensive `// RUN:` matrix drives version-specific expectations via `omp45`, `omp51`, `omp52`, `omp60` verifier prefixes. `xxx()` covers uninitialized-use warning propagation through `target` + `teams distribute simd`. `tmain<T>()` and `main()` enumerate malformed clause syntax, invalid identifiers, bad reduction list items, duplicate reductions, const/threadprivate/shared misuse, overloaded-operator constraints, and version-specific deprecation/removal of `-` reduction. Helper types `S1`..`S6`, globals `a/b/ba/c/ca/f/h/k/o`, `threadprivate` declarations, and namespace alias `B::x` are intentionally shaped to trigger specific semantic paths.

Dependencies: relies on Clang’s `-verify` comment checker, OpenMP pragma parsing/semantic analysis, C++ access control, overload resolution, incomplete-type handling, template instantiation diagnostics, and threadprivate/shared data-sharing rules. `omp_default_mem_alloc` is referenced only to test `allocate` clause parsing attached to the same directive.

Integration role: this is a compiler regression test for the OpenMP front end, especially the reduction-clause validator on the composite `teams distribute simd` construct and its interaction with language rules and OpenMP-version feature gates.

Risks: diagnostic text is brittle by design, so wording/order changes in Clang diagnostics can require mass updates. Coverage is dense and repetitive, which helps regression protection but makes intent harder to scan. The file mixes reduction tests with some `allocate` parsing cases, so failures may not localize immediately to one subsystem.

Study notes: read it as a catalog of reduction failure modes. The most useful anchors are the type fixtures: `S2` tests private `operator+`, `S4/S5` test inaccessible constructors, `S6` tests missing assignment viability, `h/B::x` test threadprivate exclusion, and `j/q/p/r` test “same object in all threads” and duplicate-clause rules. The OpenMP 6.0 expectations around `-` are a key version delta.
