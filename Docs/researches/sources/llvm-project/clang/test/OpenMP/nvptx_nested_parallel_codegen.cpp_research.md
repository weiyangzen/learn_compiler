# Research: sources/llvm-project/clang/test/OpenMP/nvptx_nested_parallel_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_nested_parallel_codegen.cpp`
- Purpose: verifies nested parallel regions on NVPTX CUDA mode when shared state is passed through multiple outlining layers and updated atomically.
- Important symbols/configuration: `work(int *C)` with `#pragma omp atomic`, `use(int *C)` with `parallel num_threads(2)`, and `main()` with a `target` region that calls `use(&C)` directly and inside another `parallel num_threads(2)`.
- Dependencies/integration: IR checks cover `__kmpc_target_init`, `__kmpc_parallel_60`, wrapper functions, capture arrays, and `atomicrmw add` for the increment. Both 64-bit and 32-bit NVPTX variants are checked.
- Risks/study notes: pointer-indirection through captures is the main subtlety: `use()` captures `C` by address, then the outlined body loads through that extra level before calling `work()`. Good study case for nested outlining plus atomic correctness on device code.
