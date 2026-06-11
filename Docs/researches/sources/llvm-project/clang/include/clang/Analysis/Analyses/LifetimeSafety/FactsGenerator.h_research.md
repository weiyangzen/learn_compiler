# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/FactsGenerator.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/FactsGenerator.h`
- Purpose: traverses AST/CFG elements to generate lifetime facts for each CFG block.
- Important symbols:
  - Visitor entrypoints for many AST nodes: `VisitDeclStmt`, `VisitDeclRefExpr`, `VisitCallExpr`, `VisitReturnStmt`, `VisitBinaryOperator`, `VisitCXXDeleteExpr`, etc.
  - Transfer helpers: `flow`, `flowOrigin`, `killAndFlowOrigin`, `handleAssignment`, `handleFunctionCall`, `handleInvalidatingCall`, `handleDestructiveCall`, `handleMovedArgsInCall`.
  - Cleanup/CFG lifecycle helpers: `handleLifetimeEnds`, `handleFullExprCleanup`, `handleExitBlock`.
  - Test support: `handleTestPoint`.
  - `UseFacts` map tracks `UseFact*` per expression so writes can retroactively reclassify reads.
- Dependencies: `StmtVisitor`, lifetime fact/origin infrastructure, `AnalysisDeclContext`, CFG, LLVM small vectors.
- Integration role: front end of lifetime analysis pipeline. It converts AST semantics into a per-block sequence of facts later consumed by dataflow analyses.
- Risks / subtle points:
  - Correct block-local fact ordering is critical, especially for `EscapesInCurrentBlock` being appended after expiration facts.
  - Alias between AST expressions and use facts is used to convert reads into writes; incorrect expression identity matching would misclassify uses.
  - Many helper paths depend on lifetime-annotation heuristics (`GSL`, invalidation methods, moved args), so policy drift here affects the whole analysis.
- Study notes: this is where most semantic modeling lives. Follow `handleAssignment`, `handleFunctionCall`, and cleanup handlers first; they likely explain most generated fact patterns.
