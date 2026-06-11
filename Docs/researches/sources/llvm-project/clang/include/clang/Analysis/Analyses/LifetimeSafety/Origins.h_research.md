# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Origins.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Origins.h`
- Purpose: symbolic origin system for pointer-like objects, including origin lists for multiple levels of indirection and manager APIs for declarations/expressions.
- Important symbols:
  - `OriginID`, `Origin` (points to `ValueDecl` or `Expr`, plus tracked `Type*`).
  - `OriginList`: linked structure representing nested indirection layers.
  - `OriginManager`: creation/retrieval APIs for decls, exprs, single-origin wrappers, implicit `this`, origin dumping, coverage stats.
  - Helper `doesDeclHaveStorage`.
- Dependencies: AST decl/expr/type APIs, `LifetimeStats`, `Utils`, `AnalysisDeclContext`, LLVM support.
- Integration role: origin lists are the abstract carriers used by facts and dataflow to represent what loans a variable/expression may hold.
- Risks / subtle points:
  - Expression origins depend on value category; lvalues get an implicit reference-like outer origin, which is a modeling choice users must understand.
  - `ExprToList` / `DeclToList` cache AST-node identity; reuse assumes AST immutability during analysis.
  - Lifetime-annotated non-pointer types are tracked via `LifetimeAnnotatedOriginTypes`, so origin tracking is broader than raw pointer/reference types.
- Study notes: this is the other foundational concept besides loans. Read the examples in comments; they explain the indirection-list model better than the API alone.
