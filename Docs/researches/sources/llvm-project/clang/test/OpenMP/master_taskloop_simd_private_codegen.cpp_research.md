# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_private_codegen.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_private_codegen.cpp`
- Purpose: IR regression for `private(...)` lowering on `master taskloop simd`, with class/object, array, lambda, block, template, and simd-only variants.
- Important symbols: `S<T>` supplies non-trivial construction/destruction; `tmain<T>` and `main` allocate private task storage for scalars, arrays, and class objects; `MAIN_DUP`/`TMAIN_DUP` reconstruct duplicate task privates; destructor helpers tear down non-trivial copies.
- Dependencies/configuration: full mode checks `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, and a trailing `#pragma omp task`; `SIMD-ONLY0` ensures those runtime calls vanish with `-fopenmp-simd`.
- Integration role: validates that private variables are not captured from original storage, but are instead default-initialized inside the task object and remapped into the outlined task body.
- Risks/study notes: layout/constructor expectations are brittle; this file is useful for contrasting `private` with `lastprivate`, since here there is no copy-back path and capture structs are intentionally empty.
