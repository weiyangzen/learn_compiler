# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_private_messages.cpp

Source group: `group-005968-91a16b1e7661`
Grouped report: `Docs/researches/groups/group-005968-91a16b1e7661_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_private_messages.cpp`
- Purpose: semantic diagnostics for `private(...)` on `target teams distribute simd`, including allocator-related clause interactions and older OpenMP-version gating.
- Important configuration: `// RUN:` lines split OpenMP 4.0/4.5 (`le45`) from current behavior and also cover `-fopenmp-simd`; diagnostics are inline.
- Important symbols: allocator handles such as `omp_thread_mem_alloc` and `omp_default_mem_alloc` are declared to test `allocate`/`uses_allocators`; `S1`..`S5` cover incomplete types, const objects, shared statics, and inaccessible constructors; `h` is `threadprivate`; `main()` enumerates malformed syntax and illegal variable categories.
- Dependencies: Clang OpenMP parser/semantics, C++ access control, const qualification rules, data-sharing analysis, and OpenMP allocator-clause support.
- Integration role: checks that `private` only accepts variable names, rejects const/incomplete/threadprivate/shared entities, catches conflicts with `firstprivate` and `map`, and warns about thread-trait allocators on this directive; `uses_allocators` is explicitly version-gated for older OpenMP modes.
- Risks: allocator diagnostics are easy to churn as OpenMP allocator support evolves; combined-clause tests with many parser errors in one pragma can be recovery-sensitive.
- Study notes: this file is a good reference for what Clang considers non-privatizable on this construct, especially the distinction between `const` objects with mutable fields versus plain const scalars/arrays.
