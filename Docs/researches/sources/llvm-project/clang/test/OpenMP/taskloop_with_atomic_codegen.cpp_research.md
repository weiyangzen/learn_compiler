# Research: sources/llvm-project/clang/test/OpenMP/taskloop_with_atomic_codegen.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_with_atomic_codegen.cpp`
- Purpose: verifies that a `taskloop` containing `#pragma omp atomic` still lowers correctly and firstprivatizes captured state.
- Important symbols/config: `main` has `unsigned occupanices = 0;` and a one-iteration `taskloop` whose body atomically increments it; `CHECK` requires a `__kmpc_taskloop` call and an `atomicrmw add` against the firstprivate pointer inside the outlined task.
- Integration/risk/study notes: paired `-fopenmp` and `-fopenmp-simd` runs ensure runtime calls exist only in full OpenMP mode; the study value is the interaction between task outlining and atomic access to captured locals.
