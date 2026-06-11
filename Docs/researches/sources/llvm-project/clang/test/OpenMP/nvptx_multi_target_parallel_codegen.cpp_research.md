# Research: sources/llvm-project/clang/test/OpenMP/nvptx_multi_target_parallel_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_multi_target_parallel_codegen.cpp`
- Purpose: checks nested interaction of `target parallel` and a callee containing its own `parallel` region under NVPTX CUDA mode.
- Important symbols/configuration: `work()`, `use()` with `#pragma omp parallel`, and `main()` with both `target parallel` and plain `target` calling `use()`. Separate checks exist for 64-bit and 32-bit NVPTX pointer widths.
- Dependencies/integration: key runtime flow is `__kmpc_target_init` around target regions and `__kmpc_parallel_60` for both the outer target-parallel region and the inner `use()` parallel region. Wrapper generation via `__kmpc_get_shared_variables` is also checked.
- Risks/study notes: this is a compact reference for how an already-offloaded function can still spawn a regular device-side OpenMP parallel region. The plain `target` case is useful contrast: it calls `use()` directly without an extra outer device parallel launch.
