# Research: sources/llvm-project/clang/test/OpenMP/task_if_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_if_codegen.cpp`
- Purpose: IR regression for `task if(...)` and `if(task: ...)`, including immediate execution (`if0`) versus deferred task creation and combinations with `depend(...)`.
- Important configuration: tested for OpenMP 4.5 and default version, with PCH; `-fopenmp-simd` variants assert no runtime calls.
- Symbols/dependencies: `fn1`-`fn10`, global `Arg`, templated `tmain`, `gtid_test` parallel wrapper, and runtime calls `__kmpc_omp_task_begin_if0`, `__kmpc_omp_task_complete_if0`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`.
- Integration role: verifies codegen control flow for serialized tasks versus normal tasks, plus the dependency-aware fallback path when `if` is false.
- Risks/study notes: extremely ABI- and CFG-sensitive; useful for understanding how `if(task: ...)` lowers differently from plain `if(...)` and how dependency metadata is built.
