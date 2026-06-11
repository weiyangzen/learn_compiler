# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_codegen.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_codegen.cpp`
- Purpose: host/offload codegen regression test for `reduction(+:r)` on `distribute parallel for` in both `main()` and templated `tmain(T &r)`.
- Important symbols: `tmain(T &r)` maps `r` `tofrom` into a target region and reduces over it; `main()` performs the same pattern with `int r`. The loop body is intentionally minimal so the reduction lowering dominates the IR.
- Configuration: broad matrix over OpenMP 4.5 and default version, 64-bit and 32-bit targets, PCH/non-PCH, and `-fopenmp-simd` runs that assert absence of runtime/offload calls.
- Dependencies: FileCheck only locks the essential structure: `__tgt_target_kernel` for offload launch, `__kmpc_fork_teams`, nested `__kmpc_fork_call`, and reduction runtime calls `__kmpc_reduce_nowait` / `__kmpc_end_reduce_nowait`.
- Integration role: confirms that the combined `target` + `teams` + `distribute parallel for reduction` lowering creates the expected nested offload/teams/parallel structure and emits runtime reduction handling in the innermost worker region.
- Risks: less brittle than the private-codegen test because checks are structural, but still tied to current runtime API selection (`reduce_nowait`) and outlining depth.
- Study notes: this is the simplest reduction codegen specimen in the set; use it to understand the canonical lowering path before reading the much denser reduction diagnostics coverage.
