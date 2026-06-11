# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_codegen.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_codegen.cpp`
- Purpose: codegen test for `proc_bind(...)` lowering on `distribute parallel for`, specifically ensuring correct OpenMP runtime binding mode is pushed before the nested parallel region executes.
- Important symbols: `tmain<T>()` uses `proc_bind(master)`; `main()` uses `proc_bind(spread)` and `proc_bind(close)` in separate offloaded loops. `struct S` is present but largely incidental in this file.
- Configuration: runs under OpenMP 4.5 semantics (`-fopenmp-version=45`) and default OpenMP, with `powerpc64le` offload target and PCH/non-PCH variants; SIMD-only runs assert no OpenMP runtime/offload calls.
- Dependencies: FileCheck explicitly looks for `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, and especially `__kmpc_push_proc_bind` with numeric mode codes `4` (`spread`), `3` (`close`), and `2` (`master`).
- Integration role: verifies that the front-end/lowering pipeline preserves `proc_bind` clause semantics through target offload outlining and emits the binding push at the outer outlined loop body before entering the inner `parallel for` worker function.
- Risks: very sensitive to exact placement of `__kmpc_push_proc_bind`, enum value mapping, and outlining structure. Any change in when Clang models the combined directive as nested runtime calls will alter these checks.
- Study notes: the interesting bit is not loop math but runtime sequencing: offload launch -> teams outline -> `push_proc_bind` -> fork parallel workers. This file is the direct companion to the proc-bind diagnostics test.
