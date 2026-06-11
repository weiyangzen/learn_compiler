# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-parallel-for-simd.c

Source group: `group-005024-5ac0b864e578`
Grouped report: `Docs/researches/groups/group-005024-5ac0b864e578_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-parallel-for-simd.c`

Purpose: Clang AST regression test for `#pragma omp teams distribute parallel for simd` inside `#pragma omp target`. It verifies how the parser/semantic pipeline lowers several loop shapes into AST dump form, especially capture generation, implicit parameters, `collapse(...)` handling, and the absence of `openmp_structured_block` in the dump.

Important symbols/configuration:
- `// RUN: %clang_cc1 -triple x86_64-unknown-unknown -fopenmp -ast-dump %s | FileCheck --match-full-lines -implicit-check-not=openmp_structured_block %s`
  drives the test under `clang_cc1` with OpenMP enabled and checks the full AST text.
- Test entry points:
  - `test_one(int x)`: single loop, no `collapse`.
  - `test_two(int x, int y)`: nested loops, no `collapse`.
  - `test_three(int x, int y)`: nested loops with `collapse(1)`.
  - `test_four(int x, int y)`: nested loops with `collapse(2)`.
  - `test_five(int x, int y, int z)`: triple loop with only `collapse(2)`.
- Checked AST nodes include `OMPTargetDirective`, `OMPTeamsDistributeParallelForSimdDirective`, `OMPFirstprivateClause`, `OMPCollapseClause`, `CapturedStmt`, `CapturedDecl`, `OMPCapturedExprDecl`, and many `ImplicitParamDecl`s such as `.global_tid.`, `.bound_tid.`, `.previous.lb.`, `.previous.ub.`, `dyn_ptr`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`.
- The checks also validate capture kinds:
  - target region captures enclosing vars as implicit firstprivate-like fields,
  - outlined/captured records use `FieldDecl` plus `OMPCaptureKindAttr`,
  - collapsed loops synthesize linearized trip-count expressions.

Dependencies:
- Depends on Clang’s AST dumper textual format and OpenMP semantic lowering.
- Uses LLVM test infrastructure conventions: `%clang_cc1`, `FileCheck`, `CHECK-NEXT`, and regex placeholders like `{{.*}}`.
- Implicitly depends on OpenMP capture/outlining implementation details being stable enough for this test.

Integration role:
- This is not executable product code; it is a frontend conformance/regression test.
- It guards AST shape for OpenMP composite directives across target offload outlining and loop-collapse lowering.
- The file specifically links user pragmas to internal AST artifacts that later codegen/runtime lowering will rely on, so it acts as an early warning when AST formation changes.

Risks:
- Very brittle by design: it hard-codes large AST dumps, implicit parameter names, capture record layout, and outlined-expression forms.
- Small AST dumper formatting changes or benign refactors in OpenMP capture lowering can cause widespread failures.
- Reuse of loop variable name `i` across nested loops is intentional but makes the dump dense and harder to audit manually.
- `collapse(2)` checks rely on synthesized arithmetic over loop bounds; if the lowering strategy changes, this test will need coordinated updates even if semantics stay correct.

Study notes:
- Compare `test_two`, `test_three`, and `test_four` to see how `collapse(1)` leaves nested structure mostly intact while `collapse(2)` introduces extra `OMPCapturedExprDecl` linearization math.
- `test_five` is useful for understanding that `collapse(2)` only flattens the outer two loops; the third loop remains nested in the captured body.
- The repeated `CapturedStmt` / `CapturedDecl` layers reflect separate outlining boundaries for `target` and the teams/distribute/parallel/simd composite region.
- `OMPFirstprivateClause` on the target directive is implicit in the AST, showing how referenced parameters are captured into the offload region even without explicit clauses.
