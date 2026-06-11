# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_codegen.cpp

Source group: `group-005954-e9adb40597ef`
Grouped report: `Docs/researches/groups/group-005954-e9adb40597ef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_codegen.cpp`
- Purpose: codegen regression test for `proc_bind(master|spread|close)` on `target teams distribute parallel for`, using LLVM IR `FileCheck` on a PowerPC offload target.
- Important symbols/config: `main()` exercises `spread` and `close`; template `tmain<T>()` exercises `master`. The generated IR is checked for `__tgt_target_kernel`, outlined offload entrypoints, `__kmpc_fork_teams`, nested `__kmpc_fork_call`, and especially `__kmpc_push_proc_bind` with distinct enum values `4`, `3`, and `2`.
- Dependencies: `%clang_cc1`, `-fopenmp-targets=powerpc64le-ibm-linux-gnu`, PCH replay, and `FileCheck`. The `-fopenmp-simd` runs assert absence of `__kmpc`/`__tgt` calls.
- Integration role: ties front-end clause parsing to concrete runtime lowering. It also checks host fallback calls to outlined functions when `__tgt_target_kernel` returns nonzero.
- Risks: highly sensitive to IR shape, helper signatures, struct layout of `__tgt_kernel_arguments`, and numeric proc_bind encoding. Auto-generated checks reduce manual drift but still lock in lowering details.
- Study notes: the core lowering pattern is host stub -> offload entry -> teams outlined fn -> parallel outlined fn; `proc_bind` is injected at the teams-to-parallel handoff via `__kmpc_push_proc_bind`.
