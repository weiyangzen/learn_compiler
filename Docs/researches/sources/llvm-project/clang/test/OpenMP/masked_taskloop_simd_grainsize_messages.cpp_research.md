# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_grainsize_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_grainsize_messages.cpp`
`grainsize(...)` diagnostic file for `masked taskloop simd`, mirroring the non-SIMD clause checks. It covers parse errors, non-values, zero/negative arguments, duplicates, and mutual exclusion with `num_tasks`, with both dependent and concrete expressions. Its role is mainly to prove the scheduling-clause validator is reused correctly for the simd-combined directive spelling.
