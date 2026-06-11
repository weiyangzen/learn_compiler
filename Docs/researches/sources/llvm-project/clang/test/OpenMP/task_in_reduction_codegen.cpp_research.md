# Research: sources/llvm-project/clang/test/OpenMP/task_in_reduction_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_in_reduction_codegen.cpp`
- Purpose: IR regression for `taskgroup task_reduction(...)` and `task in_reduction(...)`, including scalar, class-array, and VLA reductions plus nested taskgroups and `allocate(...)`.
- Important configuration: `-no-enable-noundef-analysis` avoids noise in IR matching; PCH and `-fopenmp-simd` negative-runtime runs are included.
- Symbols/dependencies: class `S` with ctor/copy/assignment/dtor and `operator+`; reduction helper functions `.red_init*`, `.red_comb*`, `.red_fini`; runtime APIs `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`.
- Integration role: validates lowering of task reductions, private reduction descriptors, nested reduction scopes, and thread-local size plumbing for VLA reductions.
- Risks/study notes: one of the denser OpenMP codegen tests; especially useful for reduction descriptor layout and for class-type reduction lifecycle handling.
