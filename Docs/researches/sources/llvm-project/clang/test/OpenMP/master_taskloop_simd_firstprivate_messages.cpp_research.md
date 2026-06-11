# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_messages.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_messages.cpp`
- Purpose: semantic diagnostic suite for `firstprivate(...)` on `master taskloop simd`.
- Important symbols/configuration: `S1`-`S6`, `threadprivate` globals, and template `foomain` cover malformed clause syntax, incomplete types, forbidden expressions, copy-constructor accessibility, const-array copying, `threadprivate` rejection, `allocate(omp_thread_mem_alloc: ...)` warnings, interaction with `lastprivate`, loop-index “predetermined as linear” restrictions, and conflict with outer `reduction`.
- Dependencies/integration role: tests combined taskloop+SIMD data-sharing semantics, which differ from plain taskloop because the loop variable becomes linear. Study notes/risk: the linear-vs-firstprivate diagnostic paths are a key distinction from non-SIMD files.
