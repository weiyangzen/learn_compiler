# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_reduction_codegen.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_reduction_codegen.cpp`
- Purpose: Codegen test for `reduction(...)` on `taskloop simd`, covering scalar, reference, VLA, array-section, threadprivate, and user-declared reduction items.
- Important setup: `S` plus `#pragma omp declare reduction(+:S:omp_out.a += omp_in.a) initializer(omp_priv = omp_orig)` exercises class reduction lowering; `main` reduces `sum`, `c[:n]`, reference `d`, and VLA `e`.
- Key symbols/checks: validates `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, synthesized reduction init/comb/fini helpers (`RED_INIT*`, `RED_COMB*`, `RED_FINI2`), and debug info entries for those helpers.
- Dependencies: Clang OpenMP reduction lowering, runtime task-reduction ABI, threadprivate cache helpers, LLVM debug metadata, and FileCheck.
- Integration role: Ensures taskloop-simd reductions are lowered to task reduction descriptors correctly, including array length/byte-size calculations and custom reduction helpers.
- Risks/study notes: This file is ABI-dense and sensitive to helper generation details. It is especially useful for studying how array-section reductions become `(base, size, init, fini, comb)` descriptors and how reference reductions collapse to pointee reductions.
