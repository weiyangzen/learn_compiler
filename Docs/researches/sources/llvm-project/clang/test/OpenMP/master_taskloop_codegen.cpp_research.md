# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_codegen.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_codegen.cpp`
Purpose: codegen coverage for `master taskloop`, including default taskgroup behavior, `nogroup`, `priority`, `grainsize`, `num_tasks`, `collapse`, cancellation, and construction-time use inside a class constructor. It also asserts that SIMD-only mode emits no OpenMP runtime.
Important symbols/configuration: `main`, struct `S`, and FileCheck patterns around `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, and `__kmpc_taskloop`. Helper task entry functions (`TASK1`-`TASK4`, `TASK_CANCEL`) are checked for loop-bound unpacking and cancellation flow.
Dependencies/integration: validates CGOpenMPRuntime taskloop lowering, task descriptor layout, bounds/step packing, and cancellation runtime calls. The constructor case shows master-taskloop emission outside ordinary function scope.
Risks/study notes: highly sensitive to task descriptor field order and runtime ABI expectations. This is the core runtime-lowering test for master-taskloop semantics.
