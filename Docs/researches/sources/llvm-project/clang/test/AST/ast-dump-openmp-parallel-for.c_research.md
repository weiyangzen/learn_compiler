# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-for.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-for.c`
Purpose: same regression pattern as above, but for `#pragma omp parallel for` without SIMD semantics. Key AST nodes are `OMPParallelForDirective`, optional `OMPCollapseClause`, `CapturedStmt`, and the implicit thread/context params; the five test cases cover simple, nested, and partially-collapsed loops. The `RUN` line again locks exact AST text and rejects `openmp_structured_block`, making this a formatting-sensitive parser/lowering test. Integration-wise, it verifies the baseline worksharing-parallel directive before more complex variants like `parallel for simd` or target offload forms. Risks/study notes: exact `DeclRefExpr` source columns differ from the SIMD file in some checks, so small dump-format shifts can break this test even when semantics are unchanged.
