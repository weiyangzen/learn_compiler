# Research: sources/llvm-project/clang/include/clang/AST/ComputeDependence.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/ComputeDependence.h`
- Purpose: declares helper functions that compute template/value/type dependence flags for many expression node kinds.
- Important symbols: the large overload set of `computeDependence(...)` for specific `Expr` subclasses, plus variants taking `ASTContext`, `TemplateDepth`, or `CanThrowResult`.
- Dependencies: `DependenceFlags.h`, exception specification types, LLVM/Clang forward declarations for a large portion of the expression AST.
- Integration role: expression constructors can delegate dependence computation to these helpers instead of embedding logic in every node type.
- Risks: the header comment is important: these are called from `Expr` constructors, so implementations must avoid touching incompletely initialized state; the overload surface must stay synchronized with newly added expression classes.
- Study notes: this file is purely an interface/contract surface; the real dependency rules live in corresponding implementation files.
