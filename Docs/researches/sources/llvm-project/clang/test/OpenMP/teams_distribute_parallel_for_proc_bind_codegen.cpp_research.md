# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_proc_bind_codegen.cpp

Source group: `group-005997-0c6284780c66`
Grouped report: `Docs/researches/groups/group-005997-0c6284780c66_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_proc_bind_codegen.cpp`
Purpose: IR/codegen regression test for `proc_bind(...)` on `target teams distribute parallel for`, specifically checking that Clang emits the correct runtime binding mode for `spread`, `close`, and `master`.

Important symbols/configuration: `tmain<T>()` uses `proc_bind(master)`; `main()` uses `proc_bind(spread)` and `proc_bind(close)`. `RUN:` lines cover normal OpenMP, PCH, and `-fopenmp-simd` negative checks. `S` and `foo()` are effectively scaffolding; the real signal is the loop lowering and runtime calls.

Dependencies: OpenMP offload/runtime codegen via `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, and especially `__kmpc_push_proc_bind`. FileCheck asserts the exact proc-bind enum values pushed: `spread -> 4`, `close -> 3`, `master -> 2`.

Integration role: Verifies that `proc_bind` survives combined-directive lowering through both the teams outline and nested parallel outline, and that offloaded regions with no mapped user variables still get correct kernel-argument packaging and loop partitioning. It also confirms `-fopenmp-simd` does not emit OpenMP/offload runtime calls.

Risks: The test is tightly coupled to runtime enum values and current outlined-function structure; changes in runtime constants or lowering strategy will break it. Because the loop bodies are empty, the coverage is specifically about control/runtime orchestration, not user-variable behavior.

Study notes: The most useful reading path is `main` then the three offloading regions. Each region has the same loop skeleton; only the `__kmpc_push_proc_bind` argument changes. That makes this a clean reference for how clause semantics are encoded into runtime calls.
