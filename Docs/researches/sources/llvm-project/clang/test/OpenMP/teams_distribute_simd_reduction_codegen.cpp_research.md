# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_reduction_codegen.cpp

Source group: `group-006011-ce5ce9371c37`
Grouped report: `Docs/researches/groups/group-006011-ce5ce9371c37_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_reduction_codegen.cpp`
Purpose: IR codegen regression test for `reduction(+: ...)` on `target teams distribute simd`, covering both offloaded reductions and simd-only reductions.

Important symbols/configuration: template `tmain<T>()` reduces a local scalar `t_var`; `main` reduces static `sivar`; `LAMBDA` mode checks reduction state through nested lambdas. In offload configurations, the checks verify host-side marshaling of the reduced variable into target kernel arguments, per-team/private reduction temporaries (`SIVAR1`, `T_VAR1`), runtime reduction calls (`__kmpc_reduce`, `__kmpc_end_reduce`), the generated reduction combiner function, and the atomic fast path. In `-fopenmp-simd` mode, the same reduction is lowered to a simple local accumulator merged back after the loop.

Dependencies/integration role: depends on OpenMP offload runtime entry points, teams outlined functions, static loop scheduling helpers, and target ABI differences between 64-bit and 32-bit lowering. The `RUN:` matrix mirrors the private-codegen test: full OpenMP vs simd-only, PCH replay, two targets, plus lambda variants.

Risks: very sensitive to lowering strategy. Changes in reduction runtime API usage, combiner emission, atomics selection, captured-variable ABI, or even pointer-size-driven temporary casting will invalidate many checks at once.

Study notes: this file is the clearest visible example of how Clang splits a reduction into three layers: host argument marshaling, per-thread/private accumulation inside the outlined loop, and a final combine step through `__kmpc_reduce` or a direct merge in simd-only mode.
