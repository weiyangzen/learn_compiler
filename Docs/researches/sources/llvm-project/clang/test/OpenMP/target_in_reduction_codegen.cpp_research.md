# Research: sources/llvm-project/clang/test/OpenMP/target_in_reduction_codegen.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_in_reduction_codegen.cpp`
- Purpose: IR regression for `target in_reduction` nested inside `taskgroup task_reduction` and `parallel`, including scalar, array, VLA, and class-type reductions.
- Important symbols/configuration: class `S` supplies nontrivial ctor/copy/dtor and `operator+`, forcing reduction init/fini/combine helpers. `main` creates outer `task_reduction(+ : a, b, argc)` and inner `task_reduction(- : c, d)`; the `target in_reduction(+ : a)` loop uses `d[a]`.
- Dependencies: OpenMP C++ codegen on x86_64 Darwin, PCH replay, VLA support, and many runtime entry points such as `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_omp_task_alloc`, `__kmpc_task_reduction_get_th_data`.
- Integration role: validates ABI glue between Clang-generated target tasks and libomp task-reduction runtime structures.
- Risks/study notes: this is one of the more ABI-heavy tests in the subset. Study the generated `.red_init`, `.red_comb`, and `.omp_task_entry.` helpers: they show how reduction storage is allocated, combined, and threaded into the target outlined function.
