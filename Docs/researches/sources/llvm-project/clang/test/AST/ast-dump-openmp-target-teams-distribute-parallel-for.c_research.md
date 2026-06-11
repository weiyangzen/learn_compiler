# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-parallel-for.c

Source group: `group-005022-870f1a04da6d`
Grouped report: `Docs/researches/groups/group-005022-870f1a04da6d_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-parallel-for.c`

This is a Clang AST regression test for the combined OpenMP directive `#pragma omp target teams distribute parallel for`. The `RUN:` line invokes `%clang_cc1 -fopenmp -ast-dump` and checks the full textual AST with `FileCheck`, while `-implicit-check-not=openmp_structured_block` asserts that unwanted structured-block nodes do not appear.

Important symbols and configuration:
- `test_one` through `test_five` are minimal fixtures covering 1-loop, 2-loop, and 3-loop bodies plus `collapse(1)` and `collapse(2)`.
- The primary AST node under test is `OMPTargetTeamsDistributeParallelForDirective`.
- `OMPCollapseClause` is expected only in `test_three`, `test_four`, and `test_five`, with constant values `1` or `2`.
- `OMPFirstprivateClause` is implicitly synthesized for referenced parameters (`x`, `y`, `z`), and the checks verify captured `DeclRefExpr` nodes marked as `refers_to_enclosing_variable_or_capture`.
- The dump is expected to include multiple nested `CapturedStmt`/`CapturedDecl` layers, implicit capture records, `OMPCaptureKindAttr`, and OpenMP runtime-facing implicit parameters such as `.global_tid.`, `.bound_tid.`, `.previous.lb.`, `.previous.ub.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, `dyn_ptr`, and `__context`.
- `AlwaysInlineAttr` on one captured region is also part of the golden output.

Dependencies and integration role:
- Depends on Clang’s AST dumper format, OpenMP semantic lowering, and LLVM’s `FileCheck` test harness.
- Lives in `clang/test/AST`, so its role is not runtime validation but AST-shape regression coverage for OpenMP front-end behavior.
- The nested loop fixtures verify how combined directives are represented after capture lowering, including how loop bounds and captured variables are threaded through implicit contexts.

Risks:
- Extremely brittle: checks are line-for-line and include internal implicit nodes, parameter names, and capture layering, so benign AST formatting or implementation refactors can break the test.
- The repeated loop variable name `i` in nested loops intentionally stresses scoping/capture behavior, but it also makes failures harder to read.
- `test_five` uses `collapse(2)` on three nested loops; the check confirms the clause value and preserved third inner loop structure, which is useful but easy to misread if expecting full 3-loop collapsing.

Study notes:
- Compare `test_two` vs. `test_three`: both have two nested loops, but only `test_three` expects an explicit `OMPCollapseClause(1)`, showing that an explicit no-op collapse is still represented in the AST.
- Compare `test_three` vs. `test_four`: same source shape, different collapse count, useful for seeing whether clause metadata changes independently of visible loop nesting.
- `test_one` is the smallest example for understanding the capture stack before reading the larger duplicated patterns in later tests.
