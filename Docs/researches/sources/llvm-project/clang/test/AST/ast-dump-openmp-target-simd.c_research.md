# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-simd.c

Source group: `group-005021-9ad5d6ac0874`
Grouped report: `Docs/researches/groups/group-005021-9ad5d6ac0874_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-simd.c`
- Purpose: AST-dump regression test for `#pragma omp target simd`. It checks that Clang builds and prints the expected AST for plain, nested, and `collapse(...)` loop forms under `-fopenmp`.
- Configuration: `// RUN:` invokes `%clang_cc1 -triple x86_64-unknown-unknown -fopenmp -ast-dump` and pipes to `FileCheck` with `--match-full-lines` plus `-implicit-check-not=openmp_structured_block`, so the test is sensitive to exact node spelling and to absence of structured-block wrapper nodes.
- Important symbols: the checked root node is `OMPTargetSimdDirective`; clause coverage includes implicit `OMPFirstprivateClause` and explicit `OMPCollapseClause` with `ConstantExpr` values `1` and `2`. The body is validated through nested `CapturedStmt`/`CapturedDecl`, `ForStmt`, `VarDecl`, `DeclRefExpr`, `CapturedRecordAttr`, and `OMPCaptureKindAttr`.
- Dependencies and integration role: depends on Clang AST dumping, OpenMP semantic analysis, and FileCheck. It specifically exercises how `target simd` is lowered into capture/outlining machinery, including implicit params like `.global_tid.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, `__context`, and `dyn_ptr`.
- Behavioral coverage: `test_one` checks a single loop; `test_two` nested loops without collapse; `test_three` and `test_four` verify `collapse(1)` vs `collapse(2)` AST clause emission; `test_five` shows `collapse(2)` on three loops, so the AST must still retain the third loop while only the first two are part of the collapse clause.
- Risks: highly brittle to AST printer formatting, implicit parameter naming, capture-layer ordering, and source locations. Reusing loop variable name `i` in every nesting level is intentional for scope testing but makes the expected tree harder to read and maintain.
- Study notes: parm references inside outlined regions are expected to appear as `refers_to_enclosing_variable_or_capture`, while final outer references lose that suffix. The repeated captured-region layers are the key thing to understand: this test is validating outlining structure as much as directive spelling.
