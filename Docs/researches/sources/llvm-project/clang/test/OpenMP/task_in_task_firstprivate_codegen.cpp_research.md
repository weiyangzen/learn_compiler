# Research: sources/llvm-project/clang/test/OpenMP/task_in_task_firstprivate_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_in_task_firstprivate_codegen.cpp`
- Purpose: focused regression proving a variable used inside nested tasks is firstprivatized on the outer task.
- Important configuration: normal OpenMP plus `-fopenmp-simd` negative-runtime runs; tiny IR pattern set.
- Symbols/dependencies: single local `double var`, two stacked `#pragma omp task`, and `__kmpc_omp_task_alloc` / `__kmpc_omp_task` checks on the outer task object.
- Integration role: guards capture propagation through nested task creation.
- Risks/study notes: minimal but important for default data-sharing behavior in nested explicit tasks; useful as a small reproducer when larger firstprivate tests are too noisy.
