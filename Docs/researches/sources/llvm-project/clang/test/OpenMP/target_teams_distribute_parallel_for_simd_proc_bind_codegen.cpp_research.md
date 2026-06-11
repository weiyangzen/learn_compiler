# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_proc_bind_codegen.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_proc_bind_codegen.cpp`
- Purpose: IR/codegen regression test for `proc_bind(...)` on `target teams distribute parallel for simd`, including PCH replay and both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: `main()` emits `proc_bind(spread)` and `proc_bind(close)`; template `tmain<T>()` emits `proc_bind(master)`. `RUN:` lines target offloading to `powerpc64le-ibm-linux-gnu`; `CHECK1` validates offload IR, `CHECK3` validates the `-fopenmp-simd` fallback shape.
- Dependencies: Clang OpenMP offload lowering, `__tgt_target_kernel`, outlined device-entry functions, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, and `__kmpc_push_proc_bind`.
- Integration role: Confirms that composite directive lowering creates the expected host launch packets plus nested outlined regions, and that `proc_bind` becomes the right runtime enum in device IR: `master -> 2`, `close -> 3`, `spread -> 4`.
- Risks: Very sensitive to IR layout, helper signatures, launch packet layout, and runtime enum encodings. The `-fopenmp-simd` path does not offload and mostly proves the clause is ignored/flattened into plain loop IR without `proc_bind` runtime calls.
- Study notes: The generated structure is consistently two-level for full offload (`fork_teams` then inner `fork_call` for the parallel-for region). The `struct S` fixture is effectively unused and only provides a nominal C++ type environment.
