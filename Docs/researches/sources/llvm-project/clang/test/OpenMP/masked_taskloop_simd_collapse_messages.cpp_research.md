# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_collapse_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_collapse_messages.cpp`
`collapse` diagnostics for the SIMD-combined form. It mirrors the non-SIMD file but ensures messages mention `#pragma omp masked taskloop simd` and that loop-count expectations are enforced for the combined directive. Useful for studying how shared clause parsers are reused while directive names and associated-loop rules stay specialized.
