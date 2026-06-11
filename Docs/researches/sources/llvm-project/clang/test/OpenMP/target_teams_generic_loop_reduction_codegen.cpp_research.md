# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_reduction_codegen.cpp

Source group: `group-005975-2a2004e356fd`
Grouped report: `Docs/researches/groups/group-005975-2a2004e356fd_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_reduction_codegen.cpp`
Purpose: codegen regression for `#pragma omp target teams distribute parallel for reduction(+: ...)`, covering plain code, template instantiation, and a lambda-capture variant. It checks both normal OpenMP lowering and that `-fopenmp-simd` does not emit OpenMP/offload runtime calls.

Important symbols/configuration: `tmain<T>()`, `main()`, static `sivar`, `LAMBDA`-guarded lambda body, and FileCheck prefixes `CHECK1`/`CHECK3`/`CHECK5`. RUN lines exercise `powerpc64le` and `i386`, plus PCH replay. The generated IR is expected to build `__tgt_kernel_arguments`, call `__tgt_target_kernel`, fall back to host outlined functions on failure, and create reduction helpers such as `.omp.reduction.reduction_func`.

Dependencies: Clang `cc1`, FileCheck, OpenMP target/runtime entrypoints like `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_reduce_nowait`, and `__kmpc_end_reduce_nowait`. ABI-sensitive differences are explicitly checked: pointer alignment/array element size and `i64` vs `i32` loop-bound plumbing between `powerpc64le` and `i386`.

Integration role: validates the lowering pipeline for a combined target-teams-distribute-parallel-for generic loop with reduction, including host stub creation, offload argument packing, team-level outlined regions, nested parallel outlined regions, per-thread/private reduction temporaries, and reduction combine callbacks. The lambda case also proves captured state is threaded through nested outlined functions.

Risks: very brittle to IR shape changes, line-number changes, runtime signature changes, or auto-generated helper naming. The test is narrow in data type coverage: the template is instantiated only as `int`. `-fopenmp-simd` checks only absence of runtime calls, not alternate vector codegen quality.

Study notes: the IR shows a two-level decomposition: target entry -> teams outlined function -> inner parallel outlined function. Reductions are implemented by accumulating into local temporaries (`SIVAR1`, `SIVAR2`, `T_VAR1`, `T_VAR2`) and then combining via runtime reduction callbacks or `atomicrmw add` fast paths.
