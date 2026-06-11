# Research: sources/llvm-project/clang/include/clang/AST/DynamicRecursiveASTVisitor.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DynamicRecursiveASTVisitor.h`
- Purpose: virtual-dispatch alternative to `RecursiveASTVisitor`, designed to reduce compile time and binary size while preserving recursive AST traversal capability.
- Important symbols:
  - `DynamicRecursiveASTVisitorBase<IsConst>` with `MaybeConst<T>` for const and non-const variants.
  - Traversal control flags as member variables: `ShouldVisitTemplateInstantiations`, `ShouldWalkTypesOfTypeLocs`, `ShouldVisitImplicitCode`, `ShouldVisitLambdaBody`.
  - Core traversal entry points: `TraverseAST`, `TraverseDecl`, `TraverseStmt`, `TraverseType`, `TraverseTypeLoc`, `TraverseTemplateArgument(Loc)`, `TraverseTemplateName`, `TraverseDeclarationNameInfo`, `TraverseNestedNameSpecifier(Loc)`, concept-related traversal APIs.
  - Visit hooks: `VisitDecl`, `VisitStmt`, `VisitType`, `VisitTypeLoc`, plus per-node `Visit*`/`Traverse*` declarations generated from `DeclNodes.inc`, `StmtNodes.inc`, `TypeNodes.inc`, `TypeLocNodes.def`.
  - Data-recursion hooks for statements: `dataTraverseStmtPre`, `dataTraverseStmtPost`, `dataTraverseNode`.
- Dependencies/configuration:
  - Includes `Attr`, `ExprConcepts`, and `TypeLoc`; many detailed definitions are deferred to generated node lists.
  - Explicit extern template declarations for const and non-const base instantiations indicate out-of-line template instantiation management for binary-size control.
- Integration role:
  - Provides a runtime-polymorphic AST traversal base for clients that do not need CRTP-only customization points.
  - Covers declarations, statements, types, type locations, attributes, template entities, concepts, lambda captures, offset-of nodes, and template instantiations.
  - The documented omissions define its niche: simpler and cheaper than RAV, but less customizable.
- Risks / sharp edges:
  - Feature gaps are deliberate: no post-order traversal, no customizable `WalkUpFromX`, no custom attribute traversal, no custom `getStmtChildren()`.
  - Behavior is driven by mutable flags, so reuse of a visitor instance across passes requires care.
  - Virtual dispatch is lighter on compile time but changes performance tradeoffs versus CRTP RAV.
  - Only declarations of many traversal methods are present here; understanding actual traversal order requires corresponding definitions elsewhere.
- Study notes:
  - The file’s leading comment is essential: it defines when this class should replace `RecursiveASTVisitor`.
  - Pay attention to the distinction between `Traverse*`, `Visit*`, and `WalkUpFrom*`; even with dynamic dispatch, Clang preserves the same conceptual layers as RAV.
