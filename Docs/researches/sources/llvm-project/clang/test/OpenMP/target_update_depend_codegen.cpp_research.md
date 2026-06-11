# Research: sources/llvm-project/clang/test/OpenMP/target_update_depend_codegen.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_update_depend_codegen.cpp`
Purpose: codegen regression test for `target update` combined with `depend` and `nowait`, including task allocation and dependency descriptors. Important symbols are `%struct.kmp_depend_info`, `TASK_ENTRY*`, `SIZE*`/`MTYPE*`, and checks around `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_data_update*_mapper`; dependencies include runtime task ABI and 32/64-bit private-struct layouts. Integration role: proves that Clang lowers async target updates either as target tasks or plain tasks with correct dependency addresses, sizes, and attributes for scalars, VLAs, globals, and array sections. Risk is high brittleness to OpenMP task ABI/layout changes and to any adjustment in how dependency regions are canonicalized.
