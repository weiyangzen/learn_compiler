# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_order_codegen.cpp

Source group: `group-005974-828f4df1e54a`
Grouped report: `Docs/researches/groups/group-005974-828f4df1e54a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_order_codegen.cpp`
Purpose: codegen regression test for `#pragma omp target teams loop order(concurrent)`. It checks that accepted OpenMP 5.0 `order(concurrent)` syntax produces the expected offload/outlined structure and loop metadata.

Important symbols/configuration: the source is minimal: `gtid_test()` with a single `target teams loop order(concurrent)`. The `RUN:` lines require OpenMP 5.0, powerpc64le host/target, PCH reuse, `-fopenmp` and `-fopenmp-simd`, plus `REQUIRES: powerpc-registered-target`. In the IR, the distinctive part is the innermost outlined loop carrying `!llvm.access.group` on loads/stores and `!llvm.loop` metadata on the backedge, which is the visible lowering effect tied to `order(concurrent)`.

Dependencies/integration role: exercises Clang’s OpenMP 5.0 codegen and LLVM loop metadata emission, while still validating the standard offload ABI path through `__tgt_target_kernel`, `__kmpc_fork_teams`, and static loop scheduling calls.

Risks: very sensitive to metadata formatting and placement. If loop metadata or access-group attachment changes, the functional intent may still be correct while this test fails. Target restriction to powerpc also narrows portability of the check surface.

Study notes: compared with the non-`order(concurrent)` generic-loop tests, the interesting delta is not launch structure but metadata on the innermost loop body, which is a good place to inspect when studying how OpenMP ordering clauses influence LLVM IR.
