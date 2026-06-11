# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_codegen.cpp

Source group: `group-005954-e9adb40597ef`
Grouped report: `Docs/researches/groups/group-005954-e9adb40597ef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_codegen.cpp`
- Purpose: large codegen regression for `reduction(+: ...)` on `target teams distribute parallel for`, covering host/offload lowering, nested outlined regions, reduction helpers, lambda capture cases, and 64-bit vs 32-bit targets.
- Important symbols/config: `main()` reduces static `sivar`; template `tmain<T>()` reduces `t_var`; `LAMBDA` mode embeds nested lambdas inside the target-parallel loop. Checks cover `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_*`, per-thread local reduction temps, reduction lists, `__kmpc_reduce_nowait`, `atomicrmw add`, and generated `.omp.reduction.reduction_func` helpers.
- Dependencies: dual architecture runs (`powerpc64le`, `i386`), PCH replay, `FileCheck`, and `-fopenmp-simd` negative checks. Pointer-size differences are explicitly checked through 8-byte vs 4-byte pointer IR.
- Integration role: validates the end-to-end lowering shape for target+teams+parallel+for+reduction, including local accumulation in inner outlined functions and final combine in outer outlined functions. The lambda variant verifies capture plumbing through outlined/device code.
- Risks: very brittle to IR naming, helper signatures, reduction-list layout, and target ABI details. The lambda path adds extra instability because closure layout and capture emission can change independently of OpenMP logic.
- Study notes: read it in layers: host launch stub, outer teams region, inner parallel loop, then reduction combiner helpers. The 32-bit checks are mainly ABI sanity; the reduction algorithm is structurally the same.
