# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen.cpp

Source group: `group-005971-b586481c75f3`
Grouped report: `Docs/researches/groups/group-005971-b586481c75f3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen.cpp`
This is an OpenMP codegen regression test for `#pragma omp target teams loop` on a collapsed 2D loop with array reduction, `bind(parallel)`, `order(concurrent)`, `lastprivate(j)`, and `map(tofrom:sum)`. The source payload is intentionally small (`foo()` with `sum[10][10]`) while the bulk of the file is `FileCheck` coverage for host IR, AMDGPU device IR, and PCH round-trip stability.

Important symbols and configuration:
- `foo()` is the only user function; the pragma is the feature under test.
- `RUN:` lines exercise three paths: host/device split codegen for `amdgcn-amd-amdhsa`, normal host LLVM IR emission, and serialized PCH re-emission.
- The `HEADER` guard exists so the same source can be compiled directly and through PCH.
- Checks cover generated offload entrypoints such as `__omp_offloading_*__Z3foov_l22`, host outlined regions, device outlined regions, and multiple reduction helper functions.

Dependencies and integration role:
- Depends on Clang `-fopenmp` lowering, OpenMP offload codegen, `FileCheck`, and OpenMP runtime entrypoints such as `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_target_init`, `__kmpc_distribute_static_init_4`, `__kmpc_reduce_nowait`, and GPU reduction helpers.
- It validates that the front-end and runtime ABI agree on how a `target teams loop` with `collapse(2)` is split into teams-level distribution plus nested parallel worksharing, both on host IR and target IR.

Behavior the checks pin down:
- The collapsed `10 x 10` iteration space is linearized to `0..99`, then reconstructed with division/modulo in the inner outlined function.
- Host code launches a teams region with `__kmpc_fork_teams`, then a nested parallel region with `__kmpc_fork_call`.
- Device code enters through a kernel wrapper using `__kmpc_target_init/deinit`, then performs teams distribution and nested parallel execution.
- Reduction of `sum[10][10]` uses private temporary arrays (`SUM1`/`SUM4`) and explicit elementwise combine loops; the host path checks both critical-section and atomic fallback cases from `__kmpc_reduce_nowait`.
- `lastprivate(j)` is checked by storing `10` after the loop completes, matching the post-loop value of the inner induction variable.

Risks and brittleness:
- This test is heavily coupled to exact IR structure, helper naming patterns, scheduling/runtime call shapes, and even some literal scheduling codes, so runtime or lowering refactors can break it without semantic regressions.
- The array reduction checks are large and duplicated across host, GPU, and PCH modes, which makes maintenance expensive.
- GPU checks include low-level shuffle/inter-warp/global copy helpers; those are valuable ABI coverage but fragile against backend/runtime implementation changes.

Study notes:
- Read this as a lowering map from a single pragma to multiple outlined functions rather than as ordinary C++.
- Compare the host `.omp_outlined`/`.omp_outlined.omp_outlined` pair with the GPU kernel wrapper plus two outlined bodies; that is the clearest view of how `teams` and `parallel` are separated.
- The presence of `!llvm.access.group`/`!llvm.loop` metadata around inner loops is part of the `order(concurrent)`/loop-lowering story worth following when studying OpenMP loop semantics.
