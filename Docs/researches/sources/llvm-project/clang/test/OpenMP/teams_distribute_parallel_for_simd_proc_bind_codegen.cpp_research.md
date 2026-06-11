# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_proc_bind_codegen.cpp

Source group: `group-006005-64dc2d82cb57`
Grouped report: `Docs/researches/groups/group-006005-64dc2d82cb57_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_proc_bind_codegen.cpp`
- Purpose: IR codegen test for `proc_bind(...)` on `teams distribute parallel for simd`, checking OpenMP 4.5 lowering in full OpenMP mode versus simd-only mode.
- Important symbols/configuration: `tmain<T>()` uses `proc_bind(master)`; `main()` uses `proc_bind(spread)` and `proc_bind(close)`; `CHECK1` covers full offload/OpenMP lowering and `CHECK3` covers `-fopenmp-simd`. `HEADER` guard and PCH runs ensure the source is reusable in include/PCH mode.
- Dependencies: OpenMP runtime lowering, especially `__kmpc_push_proc_bind`; target offload entrypoints in full OpenMP mode; FileCheck; target triple `powerpc64le-unknown-unknown` with `-fopenmp-targets=powerpc64le-ibm-linux-gnu`.
- Integration role: Confirms the compiler maps clause values to runtime proc-bind enums before forking the nested parallel region: `spread` lowers to `__kmpc_push_proc_bind(..., 4)`, `close` to `..., 3`, and `master` to `..., 2`. It also shows that simd-only mode does not emit proc-bind runtime calls, because there is no nested OpenMP runtime region to bind.
- Risks: The strongest coupling is to runtime enum values and exact placement of `__kmpc_push_proc_bind` relative to loop partitioning and `__kmpc_fork_call`. If the runtime API, enum numbering, or combined-directive lowering strategy changes, this test will need synchronized updates.
- Study notes: Comparing `CHECK1` and `CHECK3` is the key lesson: `proc_bind` only has observable runtime impact when Clang lowers to real OpenMP parallel regions. In simd-only mode the clause is effectively syntax/semantic-only, so the generated loop body stays simple.
