# Research: sources/llvm-project/clang/lib/Sema/UsedDeclVisitor.h

Source group: `group-004985-3a63c5ede6f5`
Grouped report: `Docs/researches/groups/group-004985-3a63c5ede6f5_research.md`

## `sources/llvm-project/clang/lib/Sema/UsedDeclVisitor.h`
Purpose: CRTP visitor for walking statements/expressions and reporting declarations that are ODR-used.

Important symbols/configuration:
- `template <class Derived> class UsedDeclVisitor : public EvaluatedExprVisitor<Derived>`.
- Holds `Sema &S` for semantic queries such as `LookupDestructor` and base-element-type extraction.
- Dispatch points:
  - `VisitDeclRefExpr`, `VisitMemberExpr`: report referenced `FunctionDecl` / `VarDecl`.
  - `VisitCapturedStmt`, `VisitCXXBindTemporaryExpr`, `VisitCXXNewExpr`, `VisitCXXDeleteExpr`, `VisitCXXConstructExpr`, `VisitCXXDefaultArgExpr`, `VisitCXXDefaultInitExpr`, `VisitInitListExpr`.
- Extension hook: `Derived::visitUsedDecl(SourceLocation, Decl *)` is expected; base fallback `visitUsedDecl` only recurses into `CapturedDecl` / `BlockDecl` bodies.

Dependencies:
- Built on `clang::EvaluatedExprVisitor`.
- Includes `clang/Sema/SemaInternal.h`, so it is an internal Sema helper rather than public AST traversal API.
- Uses AST node classes for C++, blocks, captures, constructors, temporaries, and initializer forms.

Integration role:
- Encapsulates the “what counts as used during evaluation/walk” rules so Sema-side consumers can implement custom handling by supplying `visitUsedDecl`.
- Important for ODR-use tracking and follow-on actions like instantiation or marking declarations referenced.

Risks:
- Only explicitly treats `FunctionDecl` and `VarDecl` in several visitors; any future declaration categories needing ODR-use treatment require code updates.
- `VisitCXXDeleteExpr` conditionally looks up destructors only for complete or currently-defined records, so incomplete-type behavior is intentionally conservative.
- Base `visitUsedDecl` is not a general handler; derived classes must provide meaningful behavior or most use notifications do nothing beyond block/capture recursion.

Study notes:
- `VisitMemberExpr` manually visits the base after handling the member, rather than delegating directly, to ensure the member decl is reported first.
- This file is small but policy-dense: it documents exactly which AST constructs Sema considers to imply “used decl” edges here.
