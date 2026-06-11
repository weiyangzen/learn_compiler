# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_codegen.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_codegen.cpp`
Purpose: LLVM IR codegen test for `firstprivate` capture/copy behavior on `master taskloop`, including scalars, arrays, class types with copy constructors/destructors, globals/statics, lambdas, blocks, VLAs, and duplication helpers. SIMD-only mode must not call OpenMP runtime.
Important symbols/configuration: template `S<T>`, `tmain<T>()`, `main`, `g`, `sivar`, and FileCheck assertions for task allocation, shared capture structs, private storage layout, copy constructors, memcpy of arrays, destructor callbacks, map functions, and duplication helpers (`MAIN_DUP`, `TMAIN_DUP`). `ARRAY`, `LAMBDA`, and `BLOCKS` configurations cover specialized lowering paths.
Dependencies/integration: deeply exercises CGOpenMPRuntime taskloop private-capture ABI, C++ object lifetime codegen, lambda/block capture lowering, and task duplication support. It also checks alignment preservation for `t_var`.
Risks/study notes: one of the most ABI-sensitive tests in this set; small changes in private-layout packing or destructor strategy will break it. Use it when modifying firstprivate lowering or task-private mapping.
