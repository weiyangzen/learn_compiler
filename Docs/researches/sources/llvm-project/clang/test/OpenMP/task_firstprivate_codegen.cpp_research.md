# Research: sources/llvm-project/clang/test/OpenMP/task_firstprivate_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_firstprivate_codegen.cpp`
- Purpose: LLVM IR codegen regression for `task firstprivate(...)` over scalars, arrays, class types, aligned locals, lambdas, blocks, and array/reference parameters.
- Important configuration: runs with normal OpenMP, `-fopenmp-simd` negative runtime checks, PCH, and feature macros `LAMBDA`, `BLOCKS`, `ARRAY`.
- Symbols/dependencies: template `S<T>` with copy ctor/dtor, global `volatile double g`, static `sivar`, generated helpers such as task entry functions, private-mapping functions, and destructor callbacks; runtime ABI calls include `__kmpc_omp_task_alloc` / `__kmpc_omp_task`.
- Integration role: checks that Clang emits correct task object layout, firstprivate copying, class construction/destruction, captured-context mapping, and special handling for lambda/block captures.
- Risks/study notes: heavily coupled to IR structure and runtime ABI details; good reference for how firstprivate lowering differs from `private` and for destructor registration on task objects.
