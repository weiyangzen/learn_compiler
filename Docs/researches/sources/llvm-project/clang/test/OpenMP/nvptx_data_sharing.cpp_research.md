# Research: sources/llvm-project/clang/test/OpenMP/nvptx_data_sharing.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_data_sharing.cpp`
- Purpose: verifies NVPTX device global/shared-memory data sharing for target regions containing nested `parallel` regions with shared and private variables.
- Important symbols/configuration: `test_ds()`, locals `a`, `b`, `c`, and two outlined parallel regions. FileCheck asserts use of `__kmpc_alloc_shared` / `__kmpc_free_shared`, capture arrays, and private lowering of `c`.
- Dependencies/integration: depends on device runtime calls `__kmpc_target_init`, `__kmpc_parallel_60`, `__kmpc_get_shared_variables`, and host/device offload linkage through the generated kernel symbol.
- Risks/study notes: the test encodes concrete storage strategy: shared vars `a`/`b` become runtime-allocated shared buffers, while `private(c)` stays local in the outlined function. Good reference for how NVPTX generic-mode sharing differs between captured shared vars and private stack locals.
