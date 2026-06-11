# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_proc_bind_codegen.cpp

Source group: `group-005862-3a380b6856a9`
Grouped report: `Docs/researches/groups/group-005862-3a380b6856a9_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_proc_bind_codegen.cpp`
Purpose: IR codegen test for `proc_bind(...)` on `distribute parallel for simd`, ensuring the clause is translated into runtime calls in full OpenMP mode and ignored in `-fopenmp-simd` loop-only lowering.

Important symbols/configuration: `main()` uses `proc_bind(spread)` and `proc_bind(close)`; `tmain<T>()` uses `proc_bind(master)`. The test is pinned to OpenMP 4.5 with `-fopenmp-version=45`, uses a powerpc64le offload target, and replays through PCH. `CHECK1` covers full OpenMP offload IR; `CHECK3` covers `-fopenmp-simd`. In `CHECK1`, outlined loops call `__kmpc_push_proc_bind` before `__kmpc_fork_call`, with numeric mode arguments matching the source clauses.

Dependencies/integration role: this verifies the CodeGen handoff from pragma clause parsing to OpenMP runtime ABI, plus offload kernel packaging via `__tgt_target_kernel` and outlined team/parallel helpers.

Risks: IR is fragile to loop-lowering changes, runtime enum encoding, and helper outlining structure. The test also depends on exact interaction between combined directives and proc-bind insertion points; moving the call relative to scheduling code would break it.

Study notes: the sharp comparison is `CHECK1` versus `CHECK3`. Full OpenMP mode emits offload packaging and `__kmpc_push_proc_bind`; `-fopenmp-simd` emits only serially lowered loops with no runtime proc-bind calls, showing that the clause matters only when the parallel runtime path is active.
