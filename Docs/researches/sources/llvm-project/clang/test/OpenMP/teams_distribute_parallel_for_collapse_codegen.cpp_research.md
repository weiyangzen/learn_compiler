# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_codegen.cpp

Source group: `group-005992-a7ec404178b9`
Grouped report: `Docs/researches/groups/group-005992-a7ec404178b9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_codegen.cpp`
- Purpose: host-side codegen regression test for `#pragma omp target teams distribute parallel for collapse(...)`, covering template member functions, templated free functions, fixed-size arrays, VLAs, and both 64-bit `powerpc64le` and 32-bit `i386` targets.
- Configuration: split by `CK1` and `CK2`; each mode is compiled directly and through PCH. `-fopenmp-simd` runs assert that no OpenMP/offload runtime calls appear, while `-fopenmp` runs are checked with `FileCheck` prefixes `CHECK1/3/9/11`.
- Important symbols: `SS<T,X,Y>::foo`, `teams_template_struct`, `tmain<T,n,m>`, `main`, and the generated offload entrypoints such as `__omp_offloading_*`, `.omp_outlined`, `.omp_outlined.omp_outlined`.
- Dependencies visible in checks: Clang offload runtime entry `__tgt_target_kernel`; OpenMP runtime scheduling/launch helpers `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_8`, `__kmpc_for_static_fini`; LLVM stack/VLA helpers `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.
- Integration role: verifies how Clang lowers collapsed loop nests into a flattened induction variable, reconstructs original `i/j`, builds `__tgt_kernel_arguments`, emits fallback host execution when offload fails, and adjusts ABI details for pointer width and VLA shape.
- Risks: very brittle to harmless IR changes because checks pin exact allocas, alignments, loop bounds, and line-derived offload symbol suffixes; also sensitive to OpenMP runtime ABI changes and to how VLA extents are materialized on 32-bit vs 64-bit targets.
- Study notes: the core pattern is `target` launch on host, then `fork_teams`, then an outer static-scheduled combined iteration range, then an inner `fork_call` for parallel worksharing. `collapse(2)` is implemented by flattening to a single trip count (`X*Y` or `n*m`) and recovering indices via divide/remainder.
