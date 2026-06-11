# Research: sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_codegen.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_codegen.cpp`
- **Purpose:** IR/codegen test for mapping an array of `D` where `D` contains nested-mapped `C`.
- **Important symbols/configuration:** Verifies `.offload_sizes = [120, 0]`, `.offload_maptypes = [35, 288]`, host stub emission, outlined target region, and generated mapper functions `.omp_mapper._ZTS1D.default` and `.omp_mapper._ZTS1C.default`.
- **Dependencies/integration role:** Drives `%clang_cc1` with offloading enabled and checks interaction with libomptarget entry points such as `__tgt_target_kernel`, `__tgt_push_mapper_component`, and `__tgt_mapper_num_components`.
- **Risks/study notes:** High brittleness: any mapper layout, maptype bit change, or component ordering change breaks the test. The most useful study area is the generated `D` mapper loop, which decomposes each array element into `e`, nested mapper call for `f`, and `h`, including array-init/delete mapper components.
