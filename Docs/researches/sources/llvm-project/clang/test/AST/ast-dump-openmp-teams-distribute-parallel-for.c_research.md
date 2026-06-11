# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-parallel-for.c

Source group: `group-005025-24f4772db427`
Grouped report: `Docs/researches/groups/group-005025-24f4772db427_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-parallel-for.c`

This is a Clang AST regression test for `#pragma omp target` followed by `#pragma omp teams distribute parallel for`. The `RUN:` line invokes `%clang_cc1` with `-fopenmp -ast-dump` and checks the full dump with `FileCheck`; `-implicit-check-not=openmp_structured_block` ensures no unexpected structured-block marker appears in the emitted AST.

Important test inputs are `test_one` through `test_five`, which progressively vary loop shape and `collapse(...)` usage:
- `test_one`: single loop under `teams distribute parallel for`.
- `test_two`: nested loops, no explicit `collapse`.
- `test_three`: nested loops with `collapse(1)`.
- `test_four`: nested loops with `collapse(2)`.
- `test_five`: three nested loops with `collapse(2)`.

The checks assert the exact AST structure Clang builds:
- Top-level `OMPTargetDirective` wrapping `OMPTeamsDistributeParallelForDirective`.
- Implicit `OMPFirstprivateClause` entries for referenced parameters (`x`, `y`, `z`).
- Multiple `CapturedStmt` / `CapturedDecl` layers representing OpenMP outlining/capture boundaries.
- Implicit runtime/context params such as `.global_tid.`, `.bound_tid.`, `.previous.lb.`, `.previous.ub.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, `dyn_ptr`, and `__context`.
- Generated `RecordDecl` capture structs with `CapturedRecordAttr`, `FieldDecl`, and `OMPCaptureKindAttr`.
- `OMPCapturedExprDecl` nodes materializing loop bounds and collapsed iteration-space expressions.

The most notable configuration difference is `collapse` handling. `collapse(1)` adds an explicit `OMPCollapseClause` but otherwise keeps the iteration modeling close to the non-collapsed form. `collapse(2)` introduces extra captured expressions that normalize the first two loop ranges and combine them multiplicatively; the checked expression type becomes `long`, showing widened collapsed-trip-count arithmetic. In `test_five`, only the first two loops participate in that collapsed space while the third loop remains a nested `ForStmt` under the collapsed region.

Dependencies visible here are limited to Clang’s AST dumper, OpenMP parsing/semantic analysis, and LLVM’s `FileCheck` test harness. Integration-wise, this file locks down AST shape for OpenMP combined directives, especially capture lowering and collapse bookkeeping, so AST or Sema changes that alter outlining structure will surface here.

Risks:
- Extremely brittle to AST formatting or internal capture-layout changes; even benign refactors can break many `CHECK-NEXT` lines.
- Repeated nested-loop variable name `i` in inner loops intentionally stresses scoping, but also makes the test harder to read and maintain.
- The test is narrow: it validates AST form, not code generation or runtime behavior.

Study notes:
- Compare `test_two`, `test_three`, and `test_four` to isolate what `collapse(1)` and `collapse(2)` add in the AST.
- The repeated presence of `DeclRefExpr ... refers_to_enclosing_variable_or_capture` is the key signal for how outer parameters are threaded through target/teams/parallel-for outlining.
- The large duplicated capture trees suggest Clang models both the directive body and outlined helper contexts explicitly rather than collapsing them into one AST node.
