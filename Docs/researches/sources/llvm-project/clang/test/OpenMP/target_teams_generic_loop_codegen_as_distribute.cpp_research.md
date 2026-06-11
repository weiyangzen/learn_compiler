# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen_as_distribute.cpp

Source group: `group-005971-b586481c75f3`
Grouped report: `Docs/researches/groups/group-005971-b586481c75f3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen_as_distribute.cpp`
This test checks a different lowering choice for `#pragma omp target teams loop`: because the loop body contains a call to `foo(j)`, Clang should lower the outer loop as a teams `distribute`-style region instead of introducing nested parallel loop codegen. The comment states the intent directly: without an assume-no-nested-parallelism hint, presence of a call means it “must use `distribute`”.

Important symbols and configuration:
- `extern int foo(int i);` is the key dependency that forces the alternative lowering path.
- Global `int N = 100000;` drives VLA-sized local arrays `a[N]` and `b[N]` in `main()`.
- `RUN:` lines mirror the previous test: host/device offload IR, plain host IR, and PCH round-trip.
- The tested outlined entrypoints are `__omp_offloading_*_main_l27` and one outlined worker body; unlike the previous file, there is no nested parallel outlined function or reduction helper set.

Dependencies and integration role:
- Depends on Clang offload lowering, `FileCheck`, VLA lowering support (`llvm.stacksave/stackrestore` on host), and OpenMP runtime entrypoints such as `__kmpc_fork_teams`, `__kmpc_target_init/deinit`, and `__kmpc_distribute_static_init_4` or `__kmpc_for_static_init_4`.
- It serves as a regression test for the compiler’s decision logic: when the body is not safely parallelized as nested worksharing, the loop is assigned directly across teams/worksharing iterations and the inner `j` loop remains sequential.

Behavior the checks pin down:
- Host `main()` materializes VLA storage for `a` and `b`, saves/restores the stack, and forwards VLA extents plus base pointers into the offload entry.
- The offload entry passes five captured values into `__kmpc_fork_teams`: `N`, VLA extent for `a`, `a`, VLA extent for `b`, and `b`.
- The outlined region computes the iteration upper bound from `N`, guards empty ranges, and performs static distribution over the outer `i` loop only.
- Inside each assigned `i`, the inner `for (j = 0; j < N; ++j)` stays as a normal sequential loop containing the call `_Z3fooi`.
- GPU IR uses `__kmpc_distribute_static_init_4`/`fini`; host IR uses `__kmpc_for_static_init_4`/`fini`, but both preserve the same single-level structure.

Risks and brittleness:
- The test encodes exact VLA capture order and exact outlined-function signatures; changes in capture packing or ABI details will require wide check updates.
- It relies on specific loop-shape algebra for computing `0 .. N-1`, including explicit `sub/sdiv/sub` steps, which are implementation details rather than user-visible semantics.
- Because the motivating rule is described in a comment, this file is important for preserving intended lowering policy, but the policy itself may evolve as OpenMP runtime assumptions change.

Study notes:
- This is a useful contrast case against `target_teams_generic_loop_codegen.cpp`: there, the compiler forms teams plus nested parallel worksharing; here, the compiler keeps only outer-loop distribution and leaves the inner loop serial.
- Focus on the absence of reduction helpers and nested outlined parallel bodies; that absence is the main signal this test is protecting.
- The host and GPU forms are structurally similar enough to study side by side if you want to understand which parts are frontend policy and which parts are target-runtime plumbing.
