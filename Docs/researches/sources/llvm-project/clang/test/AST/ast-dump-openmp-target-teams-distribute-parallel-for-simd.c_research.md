# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-parallel-for-simd.c

Source group: `group-005021-9ad5d6ac0874`
Grouped report: `Docs/researches/groups/group-005021-9ad5d6ac0874_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-parallel-for-simd.c`
- Purpose: AST-dump regression test for the more complex combined directive `#pragma omp target teams distribute parallel for simd`. It validates that Clang emits the expected directive node and multi-level outlined AST for several loop/collapse shapes.
- Configuration: same harness pattern as the previous file: `%clang_cc1`, `-fopenmp`, `-ast-dump`, `FileCheck --match-full-lines`, and `-implicit-check-not=openmp_structured_block`. This makes it an exact-shape test, not a semantic-behavior test.
- Important symbols: the checked directive node is `OMPTargetTeamsDistributeParallelForSimdDirective`. The file still checks implicit `OMPFirstprivateClause` and explicit `OMPCollapseClause`, but the notable detail is the deeper stack of `CapturedStmt`/`CapturedDecl` layers representing target, teams/distribute, parallel-for, and simd-related outlining.
- Dependencies and integration role: depends on Clang’s OpenMP front-end and AST dumper. Compared with `target simd`, this file also verifies extra implicit scheduling/canonical-loop state such as `.bound_tid.`, `.previous.lb.`, and `.previous.ub.` in addition to `.global_tid.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, `__context`, and `dyn_ptr`.
- Behavioral coverage: `test_one` through `test_five` mirror the simpler file’s structure, but here they prove the AST shape for a combined OpenMP construct across one-loop, two-loop, and three-loop nests, plus `collapse(1)` and `collapse(2)`.
- Risks: even more brittle than the `target simd` test because the expected dump includes many more implicit nodes and parameters. Any refactor in OpenMP outlining layers, loop canonicalization metadata, or AST-print ordering can break large parts of this file.
- Study notes: this file is best read as a snapshot of front-end lowering strategy. The extra `CapturedStmt` nesting and loop-bound params are the main distinction from the simpler `target simd` case, and they show that combined directives introduce additional internal execution/context state beyond simple variable capture.
