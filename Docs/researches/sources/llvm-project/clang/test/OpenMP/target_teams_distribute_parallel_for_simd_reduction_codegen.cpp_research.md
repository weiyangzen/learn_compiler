# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_reduction_codegen.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_reduction_codegen.cpp`
- Purpose: Large IR regression suite for `reduction(+: ...)` on `target teams distribute parallel for simd`, covering full offload vs `-fopenmp-simd`, 64-bit vs 32-bit targets, template instantiation, and lambda capture paths.
- Important symbols/config: `tmain<T>()` reduces `t_var`; `main()` reduces static `sivar`; `LAMBDA` switches to a lambda body with a nested lambda mutating the reduction variable. `CHECK1/3/5` validate offload IR, `CHECK7/9/11` validate non-offloading `-fopenmp-simd` lowering.
- Dependencies: Host offload launcher (`__tgt_target_kernel`), team/parallel outlined functions, loop scheduling runtime, reduction runtime (`__kmpc_reduce_nowait`, `__kmpc_end_reduce_nowait`), generated reduction combiner functions, and target-dependent pointer/size layouts.
- Integration role: Confirms the full lowering pipeline: host maps reduction vars into kernel args, outer teams region creates a local reduction accumulator, inner parallel region reduces into its own private accumulator, and final combination occurs via generated combiner helpers or atomic fallback.
- Risks: Extremely brittle to IR churn, line-number drift, pointer-width differences, runtime API signature changes, and lambda ABI changes. The `vec[]` local is initialized and mapped in the template path but is not used in the loop body, so it mainly exercises mapping layout rather than semantics.
- Study notes: The offload path shows two-stage reduction accumulation (`SIVAR1`/`SIVAR2`, `T_VAR1`/`T_VAR2`); the simd-only path collapses to local accumulation plus a final scalar add with no OpenMP runtime reduction calls. The lambda variant proves captured reduction storage is threaded through nested closures before the reduction combine step.
