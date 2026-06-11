# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-atomic.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-atomic.c`
- **Purpose:** Confirms that `#pragma omp atomic` lowers to an `OMPAtomicDirective` around the increment expression in the AST.
- **Important symbols/config:** `%clang_cc1 -fopenmp -ast-dump`; uses `-implicit-check-not=openmp_structured_block`; the core checked nodes are `FunctionDecl test`, `ParmVarDecl i`, `OMPAtomicDirective`, `UnaryOperator '++'`, and `DeclRefExpr i`.
- **Dependencies/integration:** Depends on OpenMP parsing and AST node emission for standalone directives inside function bodies.
- **Risks/study notes:** This is intentionally narrow: it checks AST shape, not semantic restrictions of atomic regions. Useful baseline for directive-node placement.
