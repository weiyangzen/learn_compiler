# Research: sources/llvm-project/clang/test/OpenMP/taskwait_codegen.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskwait_codegen.cpp`
- Purpose: minimal codegen regression for plain `#pragma omp taskwait`.
- Important symbols/config: template `tmain<T>` and `main` each emit a taskwait; `CHECK` only requires `__kmpc_global_thread_num` followed by `__kmpc_omp_taskwait`, and the same expectations are reused for legacy codegen and IRBuilder paths.
- Integration/risk/study notes: the SIMD-only configuration asserts absence of OpenMP runtime calls; this file is the baseline for taskwait lowering before adding dependencies or OpenMP 5.1 features.
