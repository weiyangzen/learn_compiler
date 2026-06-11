# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_codegen.cpp

Source group: `group-005937-15007fe5763f`
Grouped report: `Docs/researches/groups/group-005937-15007fe5763f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_codegen.cpp`
- Purpose: regression test for `target parallel loop` codegen with `num_threads`, `uses_allocators`, `allocate`, and `private` on both AMDGPU device IR and host IR/PCH host lowering.
- Important symbols/configuration: defines OpenMP allocator handle declarations, `omp_get_thread_num()`, `N = 64`, and `main()` with `device_result[N]`. The pragma uses `num_threads(N)`, `uses_allocators(omp_pteam_mem_alloc)`, `allocate(omp_pteam_mem_alloc: x)`, `private(x)`, and `map(from: device_result)`.
- Dependencies visible here: `REQUIRES: amdgpu-registered-target`; target/device runs use `amdgcn-amd-amdhsa`; checks expect OpenMP runtime calls `__kmpc_push_num_threads`, `__kmpc_fork_call`, `__kmpc_alloc`, `__kmpc_free`, `__kmpc_target_init`, `__kmpc_parallel_60`, and the shared-memory global `@x` on GPU (`addrspace(3)`).
- Integration role: validates that allocator-aware lowering is preserved through host and device pipelines. Host IR must push the thread count and allocate/free private storage with the specified allocator; GPU IR must materialize the same parallel-loop scheduling and write results back through mapped `device_result`.
- Risks: allocator semantics are encoded through exact runtime call sequences, so runtime API or memory-space refactors would break this test; the GPU portion is also sensitive to AMD address-space lowering details.
- Study notes: the contrast between host and GPU checks is the core lesson here. Host lowering makes `private(x)` explicit with `__kmpc_alloc/__kmpc_free`, while GPU lowering stores `x` in a shared address-space global, showing target-specific implementation choices under the same directive.
