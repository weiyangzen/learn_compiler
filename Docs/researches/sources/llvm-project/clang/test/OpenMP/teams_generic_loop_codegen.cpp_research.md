# Research: sources/llvm-project/clang/test/OpenMP/teams_generic_loop_codegen.cpp

Source group: `group-006014-5742d250e6cc`
Grouped report: `Docs/researches/groups/group-006014-5742d250e6cc_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_generic_loop_codegen.cpp`
- Purpose: regression test for non-target `#pragma omp teams loop` lowering with combined features: `reduction(+:sum)`, `collapse(2)`, `bind(parallel)`, `order(concurrent)`, and `lastprivate(j)`. It also verifies PCH round-trip emits identical IR.
- Important symbols/configuration:
  - Single function `foo()` with a 2D array reduction target `sum[10][10]`.
  - `RUN:` lines only target `x86_64-pc-linux-gnu`, with normal and PCH-restored compilation checked by `IR` and `IR-PCH`.
  - The outlined region `_Z3foov.omp_outlined` allocates a private reduction buffer `sum1`, linearizes the collapsed nest to iteration space `0..99`, reconstructs `i` and `j`, and performs the update.
  - Reduction plumbing uses `__kmpc_reduce_nowait`, `__kmpc_end_reduce_nowait`, a generated reduction combiner `_Z3foov.omp_outlined.omp.reduction.reduction_func`, and `@.gomp_critical_user_.reduction.var`.
  - `lastprivate(j)` is checked through the `DOTOMP_IS_LAST` path that stores `10` back through the captured `j` pointer.
- Dependencies: Clang OpenMP lowering, FileCheck, libomp runtime entry points (`__kmpc_fork_teams`, `__kmpc_for_static_init_4/fini`, reduction APIs), and stable PCH serialization of OpenMP AST/codegen state.
- Integration role: exercises combined-clause lowering for `teams loop` without offload, especially array reduction handling and collapsed-loop scheduling. It is a focused front-end/runtime contract test for teams outlining and reduction ABI.
- Risks:
  - Array reduction checks are verbose and sensitive to implementation details such as private-buffer initialization and combiner loop shape.
  - `collapse(2)` reconstruction is asserted explicitly through `sdiv`/`sub` math; any alternative linearization strategy would require large test updates.
  - The test visibly checks final IR shape, but some clauses (`bind(parallel)`, `order(concurrent)`) are only indirectly represented through emitted scheduling structure rather than isolated by unique runtime calls.
- Study notes:
  - Follow `_Z3foov.omp_outlined` first: it shows zero-initialization of the private reduction array, static scheduling, collapsed-index decode, `lastprivate`, then reduction merge.
  - Compare reduction case `1` vs case `2`: one path does element-wise add under the runtime reduction protocol, the other uses `atomicrmw add`.
  - `IR` and `IR-PCH` are intentionally near-duplicates; the file is also a serialization stability test, not just a codegen test.
