# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_firstprivate_messages.cpp

Source group: `group-005966-8fbc2a391cef`
Grouped report: `Docs/researches/groups/group-005966-8fbc2a391cef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_firstprivate_messages.cpp`
- Purpose: diagnostic test for `firstprivate` parsing and semantics on `target teams distribute simd`, including OpenMP 4.0/4.5 compatibility cases and `-fopenmp-simd`.
- Important symbols/configuration: `#pragma omp requires dynamic_allocators`, declared allocator handles, `xxx()` for uninitialized-use warning, incomplete `S1`, copy-sensitive classes `S2`/`S3`/`S4`/`S5`, simple `S6`, and threadprivate global `h`.
- Important coverage: malformed `firstprivate(...)` syntax, invalid expressions instead of variable names, malformed `allocate(...)` clauses, incomplete types, inaccessible or non-const copy constructors, array copying of problematic class types, threadprivate rejection, loop-induction-variable conflicts, `private`/`lastprivate`/`map` overlap, and allocator warning for `omp_thread_mem_alloc`.
- Dependencies/integration: uses Clang `-verify` with version-gated prefixes (`le45`) to pin OpenMP-version-specific behavior; tests clause interaction logic, not runtime lowering.
- Risks: expectations vary by OpenMP version, and the in-file `FIXME` shows at least one diagnostic path is unstable in 5.0+.
- Study notes: scalars and plain arrays are accepted as `firstprivate`; class types require an accessible compatible copy path. The loop variable of this directive is predetermined `linear`, so `firstprivate`/`private` on it is rejected.
