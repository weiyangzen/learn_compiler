# Research: sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_codegen.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_codegen.cpp`
- Purpose: IR codegen regression test for `taskgroup task_reduction(...)` and `allocate(...)`, including scalars, arrays, VLAs, class types, nested taskgroups, and debug info for generated reduction helpers.
- Important symbols/configuration: allocator handles (`omp_pteam_mem_alloc`, etc.) are declared to drive clause parsing; `S` has ctor/dtor/copy/`operator+` so class reductions require init/fini/combiner thunks; checks cover `__kmpc_taskred_init`, reduction descriptor arrays, helper functions like `[[AINIT]]`, `[[CCOMB]]`, `[[VLAINIT]]`, and emitted debug subprograms.
- Dependencies: OpenMP runtime task reduction ABI, LLVM IR for VLAs and helper thunks, destructor/copy-constructor emission for aggregate reduction items.
- Integration role: Validates Clang’s ABI contract for task reductions: descriptor layout, init/fini/combiner callbacks, VLA sizing, and nested taskgroup reduction initialization.
- Risks: Extremely ABI-sensitive; any change in runtime descriptor fields, helper emission order, or VLA handling will break many checks. VLA/threadprivate-cached logic is especially brittle.
- Study notes: Useful as a map of the task reduction ABI surface: scalar reductions use null fini hooks, class arrays get full init/fini/combiner hooks, and VLAs route through cached per-thread size storage.
