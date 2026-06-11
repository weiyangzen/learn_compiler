# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop-simd.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop-simd.c`
- Purpose: AST regression for `#pragma omp taskloop simd`, again covering 1-loop, 2-loop, and `collapse(1|2)` cases.
- Important symbols/configuration: key node is `OMPTaskLoopSimdDirective`; checks include `OMPCollapseClause`, implicit `OMPFirstprivateClause`, a single `CapturedDecl` holding the loop nest, and taskloop-specific implicit params `.lb`, `.ub`, `.st`, `.liter`, `.reductions` in addition to the normal task params and `__context`.
- Dependencies/integration role: validates the taskloop scheduling ABI surface visible in the AST while distinguishing the SIMD-flavored directive node from plain taskloop.
- Risks/study notes: brittle to loop canonicalization and taskloop ABI naming; the repeated `i` shadowing and the capture of `x`, `y`, and `z` make this a good study file for how taskloop-simd packages loop-control state.
