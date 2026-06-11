# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_distribute_codegen.cpp

Source group: `group-005886-b44cf0dd1a38`
Grouped report: `Docs/researches/groups/group-005886-b44cf0dd1a38_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_distribute_codegen.cpp`
- Purpose: regression test for NVPTX lowering of `#pragma omp target teams distribute` with an inner `parallel` region, focusing on distributed loop setup and shared variable plumbing.
- Important source shape: `ftemplate<char>(int n)` declares `int i;` and runs a `target teams distribute` loop from `0` to `9`; inside each distributed iteration there is `#pragma omp parallel` followed by `++i`.
- Important checked symbols/configuration:
  - `RUN:` matrix again covers 64-bit and 32-bit host/device flows, with exception-enabled duplication on the 32-bit path.
  - The outer target region uses the standard `__kmpc_target_init` / `deinit` wrapper.
  - Distributed-loop lowering is checked through `__kmpc_distribute_static_init_4`, explicit LB/UB/stride temporaries, clamp-to-9 logic, and `__kmpc_distribute_static_fini`.
  - The loop variable is device-shared via `__kmpc_alloc_shared(...)` and later released with `__kmpc_free_shared(...)`.
  - The inner `parallel` region is launched with `__kmpc_parallel_60`, passing the shared `i` through `CAPTURED_VARS_ADDRS` and a generated wrapper that calls `__kmpc_get_shared_variables`.
- Dependencies visible here: Clang OpenMP offload codegen, FileCheck, and OpenMP runtime/device support for target entry, distribute scheduling, shared allocations, and nested parallel dispatch.
- Integration role: this test exercises the boundary between teams-distribute scheduling and nested parallel execution on NVPTX, which is a key lowering path for hierarchical GPU execution.
- Risks:
  - Because the source increments `i` both in the distribute loop header and inside a nested parallel region, the semantic pattern is unusual; the test is mainly structural, not behavioral.
  - Shared-variable wrapper ABI (`__kmpc_get_shared_variables`, captured pointer arrays) is fragile under runtime interface changes.
  - Separate 32-bit and 64-bit checks duplicate a lot of structure, so drift is easy.
- Study notes:
  - This is a good file for tracing how OpenMP distribute loops become runtime-scheduled chunks before nested parallel work is launched.
  - The wrapper function is the clearest visible example here of how Clang rehydrates captured shared state for device-side nested parallel regions.
  - Compare `__kmpc_alloc_shared(i64 4)` vs `__kmpc_alloc_shared(i32 4)` to see pointer-width-sensitive runtime ABI differences.
