# Research: sources/llvm-project/clang/test/OpenMP/task_affinity_codegen.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_affinity_codegen.cpp`
- **Purpose:** codegen test for OpenMP `task affinity` lowering, including shaped expressions and iterator-based affinity lists.
- **Important symbols/config:** `main` has `#pragma omp task affinity(([a][10][a])p)` and `#pragma omp task affinity(iterator(i=0:a): p[i]) affinity(a)`; `FileCheck` inspects construction of `kmp_task_affinity_info_t` arrays, VLA sizing, `llvm.stacksave/stackrestore`, and `__kmpc_omp_reg_task_with_affinity`.
- **Dependencies/integration:** uses C++ front-end, Apple x86_64 triple, and PCH round-trip; SIMD-only runs assert no OpenMP runtime entrypoints are emitted.
- **Risks/study notes:** this is very layout-sensitive IR checking, especially around affinity count math and iterator expansion, so it can fail on benign codegen reshaping.
