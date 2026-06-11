# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_uses_allocators_codegen.cpp

Source group: `group-005975-2a2004e356fd`
Grouped report: `Docs/researches/groups/group-005975-2a2004e356fd_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_uses_allocators_codegen.cpp`
Purpose: codegen test for OpenMP 5.0 `uses_allocators` on `#pragma omp target teams loop`, specifically verifying allocator-trait mapping, runtime allocator creation, and destruction at region exit.

Important symbols/configuration: local OpenMP allocator enums/types (`omp_allocator_handle_t`, `omp_alloctrait_key_t`, `omp_alloctrait_value_t`, `omp_alloctrait_t`), `foo()`, `traits[10]`, `my_allocator`, and `uses_allocators(omp_null_allocator, omp_thread_mem_alloc, my_allocator(traits))`. RUN lines force `-fopenmp-version=50` and test both direct compile and PCH. `CHECK-64` covers a 64-bit-specific shape including `.omp_offloading.requires_reg`; `CHECK` covers the generic host codegen path.

Dependencies: OpenMP runtime calls `__kmpc_global_thread_num`, `__kmpc_init_allocator`, `__kmpc_destroy_allocator`, `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, and the offload registration helper `__tgt_register_requires(i64 1)`. The host stub first maps `traits` as firstprivate-like data into the target region.

Integration role: verifies that `traits` are transferred into the target entry, that `my_allocator(traits)` lowers to runtime allocator initialization inside the target entry function, and that allocator lifetime is scoped to the target region by an explicit destroy call after the teams region finishes. It also confirms the generic-loop lowering pattern for `target teams loop`.

Risks: coverage is intentionally shallow on semantics; the loop body is empty, so the test only proves structural lowering. The comments say “Just map the traits variable as a firstprivate variable” and “Destroy allocator upon exit,” so future runtime/API changes could require broad check updates. The dual `CHECK-64`/`CHECK` expectations add maintenance overhead.

Study notes: allocator handling happens in the device-entry-like outlined function, not in the host caller. The test also documents that `uses_allocators` causes an OpenMP “requires” registration path (`__tgt_register_requires(1)`), which is relevant for offloading feature negotiation.
