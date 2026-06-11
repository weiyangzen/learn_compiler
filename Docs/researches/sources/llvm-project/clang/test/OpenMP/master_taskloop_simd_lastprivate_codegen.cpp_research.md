# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_lastprivate_codegen.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_lastprivate_codegen.cpp`
- Purpose: codegen regression for `lastprivate` on `master taskloop simd`, including plain functions, templates, lambdas, blocks, array sections, and `-fopenmp-simd` fallback.
- Important symbols: template `S<T>` gives non-trivial ctor/dtor behavior; `tmain<T>` and `main` create scalar, array, and class lastprivate variables; helper checks cover task allocation, private storage layout, mapping callbacks, duplication callbacks, and destructor functions.
- Dependencies/configuration: full OpenMP mode expects `__kmpc_omp_task_alloc`/`__kmpc_taskloop`; `SIMD-ONLY0` asserts runtime-free lowering; `LAMBDA`, `BLOCKS`, and `ARRAY` macros split specialized subcases.
- Integration role: verifies that taskloop tasks carry private copies, that the last-iteration winner copies data back to originals, and that non-trivial class arrays get constructed/destructed correctly.
- Risks/study notes: this test is very sensitive to task-private layout and helper signature changes; useful for understanding how Clang separates “private task storage” from “copy back on last iteration” for compound `lastprivate` items.
