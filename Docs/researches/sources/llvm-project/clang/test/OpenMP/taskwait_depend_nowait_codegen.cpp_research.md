# Research: sources/llvm-project/clang/test/OpenMP/taskwait_depend_nowait_codegen.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskwait_depend_nowait_codegen.cpp`
- Purpose: codegen regression for OpenMP 5.1 `taskwait depend(...) nowait`.
- Important symbols/config: `nmain(T &argc)` emits `#pragma omp taskwait depend(in:argc) nowait`; `CHECK` requires `__kmpc_omp_taskwait_deps_51` with the final flag set to `1`, distinguishing it from the non-`nowait` form.
- Integration/risk/study notes: depends explicitly on `-fopenmp-version=51`; the test is small but ABI-relevant because the behavioral difference is encoded as a runtime argument, not a different directive shape.
