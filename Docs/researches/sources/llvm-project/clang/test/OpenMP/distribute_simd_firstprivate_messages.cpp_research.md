# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_firstprivate_messages.cpp

Source group: `group-005864-e498ae532416`
Grouped report: `Docs/researches/groups/group-005864-e498ae532416_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_firstprivate_messages.cpp`
- Purpose: negative/semantic diagnostic coverage for `firstprivate` on `#pragma omp distribute simd`, plus a few accepted cases.
- Important symbols/configuration: `omp_default_mem_alloc` for `allocate(...)` parsing; forward-declared/incomplete `S1`; classes `S2`..`S6` modeling copyability and constructor-access cases; `h` and `A::x` marked `threadprivate`; template `foomain<I, C>` instantiated as `foomain<S4, S5>`.
- Dependencies: OpenMP parser/sema, access control checks for copy constructors, threadprivate tracking, target-mapping warnings for non-trivially-copyable types, and template instantiation diagnostics.
- Integration role: covers malformed clause syntax, invalid non-variable expressions, interaction with malformed `allocate` clauses, incomplete types, threadprivate rejection, conflicts with `private`/`lastprivate`, loop-index “predetermined as linear” errors, reference variables, arrays/statics/static members that are allowed, and warnings for non-trivially-copyable objects copied into a target region.
- Risks: mixes parser, semantic, C++ access-control, and target-mapping-warning behavior in one file, so frontend changes in any one area can break expectations. Template cases intentionally defer some failures until instantiation.
- Study notes: the target context matters: many `firstprivate` cases are accepted semantically but still warn that mapping of non-trivially-copyable types is not guaranteed. The file also shows that loop iteration variables for `distribute simd` cannot be explicitly `firstprivate`, even when surrounding `parallel` regions already mention them.
