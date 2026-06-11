# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/ASTSelection.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/ASTSelection.cpp`

- Purpose: builds an AST-backed selection tree for a source range/cursor and derives code-range selections useful to refactorings.
- Important symbols: `getLexicalDeclRange`, `ASTSelectionFinder`, `findSelectedASTNodes`, `SelectedASTNode::dump`, `CodeRangeASTSelection::create`, `isInFunctionLikeBodyOfCode`, `getFunctionLikeNearestParent`.
- Core logic: traverses declarations/statements in lexical order, filters to the target file, computes per-node `SourceSelectionKind`, preserves a stack of selected nodes, and canonically rewrites some statement selections upward to parent constructs such as call expressions or Objective-C string literals.
- Dependencies: AST visitor infrastructure, lexer token utilities, source manager, Objective-C/C++ AST node kinds, `DynTypedNode`.
- Integration role: foundational selection analysis for refactoring rules that operate on expressions/statements/compound statements rather than raw source ranges.
- Risks: macro handling is explicitly incomplete; some canonicalization and compound-statement rules are marked FIXME; Objective-C implementation decl range handling uses token scanning heuristics.
- Study notes: focus on `selectionKindFor`, the stack discipline in `TraverseDecl/TraverseStmt`, and `findDeepestWithKind` because those determine what a refactoring “sees” as selected.
