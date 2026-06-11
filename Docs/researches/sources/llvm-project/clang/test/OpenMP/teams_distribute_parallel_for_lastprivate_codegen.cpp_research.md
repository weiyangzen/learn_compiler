# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_lastprivate_codegen.cpp

Source group: `group-005995-10f55ed527c9`
Grouped report: `Docs/researches/groups/group-005995-10f55ed527c9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_lastprivate_codegen.cpp`
- Purpose: LLVM IR codegen regression test for `#pragma omp target` + `teams distribute parallel for lastprivate(...)`, covering both a lambda-based case (`LAMBDA`) and a non-lambda/template case. It validates host fallback, device entry emission, and `lastprivate` lowering for scalars, references, arrays, class types, and duplicated clause entries.
- Configuration: `RUN:` lines exercise `-fopenmp` and `-fopenmp-simd`, both direct compile and PCH reuse, on `powerpc64le` and `i386` targets with matching offload triples. `-fopenmp-simd` checks explicitly assert that no OpenMP runtime/offload calls (`__kmpc`, `__tgt`) appear.
- Important symbols: template `S<T>` is the non-trivial payload type; `tmain<T>()` and `main()` build the source patterns; generated symbols checked include `__omp_offloading_*`, outlined team/parallel helpers, OpenMP runtime calls (`__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`), and offload entry calls (`__tgt_target_kernel`).
- Dependencies/integration: tightly coupled to Clang OpenMP lowering, target-offload ABI, FileCheck naming normalization, and PCH stability. The checks also encode target-dependent ABI details such as pointer width, argument passing (`i64` on PPC64LE vs `i32`/`ptr` on i386), and `__tgt_kernel_arguments` layout usage.
- What is being asserted: `lastprivate` copies occur only on the last logical iteration chunk; scalar/reference cases become private temporaries plus final stores; array/class-type cases trigger element construction, memcpy-based copy-back, destructor emission, and correct host fallback when offloading fails.
- Risks/study notes: this file is brittle by design. Any change in OpenMP outlining shape, helper signatures, mapping layout, constructor/destructor emission, or target ABI details will break checks. Study it as a specimen of current IR contracts, not as a reusable semantic example.
