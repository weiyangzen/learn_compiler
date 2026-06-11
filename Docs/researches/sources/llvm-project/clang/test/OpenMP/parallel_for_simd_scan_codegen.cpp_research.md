# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_scan_codegen.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_scan_codegen.cpp`
- Purpose: codegen regression test for `reduction(inscan, ...)` plus `#pragma omp scan inclusive/exclusive` inside `parallel for simd`.
- Important symbols: `baz(int n)` with static `a[10]` and `b`, helper calls `foo`/`bar`, and two loops testing inclusive then exclusive scan over array-section and scalar reductions.
- Configuration: full OpenMP and simd-only runs, with PCH replay; `SIMD-ONLY0-NOT` ensures no runtime calls in simd-only mode; `FileCheck` validates IR including stack save/restore, buffers, loop structure, and vectorization metadata.
- Dependencies/integration: covers advanced lowering to private scan buffers, explicit prefix-scan algorithm generation, runtime loop scheduling, array-section memcpy handling, and phase splitting around `omp scan`.
- Risks: very sensitive to IR structure and algorithm choice; even equivalent scan-lowering refactors would require major check updates.
- Study notes: key file for understanding how Clang implements `inscan` reductions: per-iteration buffering, barrier between input and scan phases, and different restore behavior for inclusive vs exclusive scans.
