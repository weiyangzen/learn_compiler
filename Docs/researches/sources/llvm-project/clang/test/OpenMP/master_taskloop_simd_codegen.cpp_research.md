# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_codegen.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_codegen.cpp`
- Purpose: LLVM IR lowering test for `master taskloop simd`, verifying runtime calls, task flags, taskgroup behavior, collapsed-loop bounds, and SIMD metadata differences between OpenMP 4.5 and 5.0.
- Important symbols/configuration: `main` and `S::S(int)` generate taskloop runtime calls with `priority`, `nogroup`, `grainsize`, `num_tasks`, `if`, `collapse`, `simdlen`, and `safelen`; FileCheck inspects `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task descriptor fields, and loop metadata like `llvm.loop.vectorize.width/enable`.
- Dependencies/integration role: validates combined taskloop+SIMD lowering and version-specific payload sizing/if-clause representation. Study notes/risk: this is ABI-sensitive and metadata-sensitive; changes in task flags, helper signatures, or vectorization metadata ordering will break it.
