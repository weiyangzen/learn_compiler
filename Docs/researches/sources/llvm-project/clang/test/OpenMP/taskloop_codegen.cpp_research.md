# Research: sources/llvm-project/clang/test/OpenMP/taskloop_codegen.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_codegen.cpp`
- Purpose: IR codegen test for `taskloop`, including implicit/explicit taskgrouping, `priority`, `nogroup`, `grainsize`, `num_tasks`, collapsed loops, cancellation, class-based loop vars, and OpenMP 6.0 `threadset`/`transparent`.
- Important symbols/configuration: `main()` contains multiple taskloop forms; `S` constructor tests taskloop inside a constructor; `St` exercises class induction variables; `CHECK6` verifies OpenMP 6.0 clause bits reflected in task flags/privates for `threadset` and `transparent`.
- Dependencies: OpenMP runtime `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_taskgroup`, cancellation runtime calls; Clang outlined task entry generation.
- Integration role: Verifies end-to-end lowering from pragma clauses to runtime task descriptors and task entry functions, including clause-dependent flags and captured state.
- Risks: IR checks depend on exact task struct layout, flag encodings, and helper naming. The OpenMP 6.0 flag values (`i32 129`, `257`, `289`) are especially ABI-coupled.
- Study notes: Compare grouped vs `nogroup` cases to see when `__kmpc_taskgroup`/`__kmpc_end_taskgroup` are emitted; the file also shows how cancellation is represented inside task entry code.
