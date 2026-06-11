# Research: sources/llvm-project/clang/test/OpenMP/taskloop_private_codegen.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_private_codegen.cpp`
- Purpose/config: LLVM IR codegen regression for `taskloop private(...)`, including PCH, lambda, blocks, and VLA-array variants; `fopenmp-simd` runs assert no runtime task calls.
- Important symbols/dependencies: template `S<T>`, `tmain<T>`, global `g`, many `FileCheck` type/layout assertions around `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, private storage structs, mapping helpers, duplication callbacks, and destructors.
- Integration/risk/study notes: verifies ABI-relevant layout of task/private payloads and lifetime handling for scalars, arrays, class types, and captures; main risk surface is silent drift in task struct layout, destructor registration, or duplicate-private initialization.
