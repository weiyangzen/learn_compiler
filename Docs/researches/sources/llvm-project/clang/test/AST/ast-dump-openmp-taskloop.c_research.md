# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop.c`
- Purpose: AST regression for plain `#pragma omp taskloop`, using the same five loop/collapse scenarios as the simd variant.
- Important symbols/configuration: the checked root is `OMPTaskLoopDirective`; expected supporting nodes include `OMPCollapseClause`, implicit `OMPFirstprivateClause`, one `CapturedDecl` for the loop nest, `AlwaysInlineAttr`, and the same taskloop implicit params `.lb`, `.ub`, `.st`, `.liter`, `.reductions`, `__context`, plus standard task wrapper parameters.
- Dependencies/integration role: baseline test for taskloop AST construction and loop-scheduling metadata without SIMD decoration.
- Risks/study notes: fragile to dump-format churn and taskloop outlining changes; comparing this file to `taskloop-simd` isolates the directive-node difference while keeping the rest of the ABI/capture structure nearly identical.
