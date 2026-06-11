# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_codegen.c

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_codegen.c`
C codegen smoke test for `omp masked taskloop simd`. Despite the `simd` spelling, the checked IR currently matches the masked-taskloop lowering skeleton: masked entry, taskgroup, task allocation, and `__kmpc_taskloop` call. Integration role is ABI-level regression coverage for the combined directive; study note is that this file does not inspect explicit vector metadata, so it mostly proves taskloop-side lowering remains wired.
