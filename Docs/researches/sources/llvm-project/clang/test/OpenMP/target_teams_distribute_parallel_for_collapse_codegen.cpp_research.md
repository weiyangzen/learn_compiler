# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_codegen.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_codegen.cpp`
- Purpose: host-side IR regression for `#pragma omp target teams distribute parallel for collapse(2)` lowering, with fixed-size arrays, templates, and VLAs.
- Important symbols/configuration: `CK1` covers `SS<T,X,Y>::foo()` and `teams_template_struct()`. `CK2` covers templated `tmain<T,n,m>()` plus `main()`. RUN lines exercise `powerpc64le` and `i386`, PCH/non-PCH, and `-fopenmp-simd`.
- Dependencies: Clang `-cc1`, FileCheck, OpenMP runtime entrypoints like `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_{4,8}`, `__kmpc_fork_call`, LLVM stack/VLA intrinsics.
- Integration role: verifies combined-loop flattening, offload argument packing, host fallback stubs, and pointer-width-specific ABI differences for both static and variable extents.
- Risks: checks are tightly coupled to exact IR shape, constant trip counts (`56087`, `20`), and struct layout; any lowering refactor will churn many assertions. `-fopenmp-simd` negative checks also guard against accidentally emitting runtime/offload calls.
- Study notes: compare `CHECK1` vs `CHECK3` and `CHECK9` vs `CHECK11` for 64-bit/32-bit ABI changes; the most informative pattern is collapsed IV reconstruction back into `i/j` via division/modulo.
