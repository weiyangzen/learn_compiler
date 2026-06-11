# Research: sources/llvm-project/clang/test/OpenMP/target_simd_codegen.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_codegen.cpp`
Purpose: LLVM IR codegen coverage for host and device sides of `target simd`, across 32/64-bit targets, OpenMP 4.5 vs 5.x, plus `-fopenmp-simd` suppression checks. Key symbols/config are `foo`, `bar`, `ftemplate`, `fstatic`, `S1::r1`, the helper/offload patterns `__tgt_target_kernel`, `__kmpc_omp_target_task_alloc`, `HVT*` fallback functions, `SIZET*`/`MAPT*` mapping tables, VLA captures, and version-specific metadata like vectorization disable and `nontemporal`; integration role is ABI-level verification of capture packing, task creation, fallback execution, and device entry emission, with risk concentrated in brittle IR shape assumptions and version-specific mapping counts.
