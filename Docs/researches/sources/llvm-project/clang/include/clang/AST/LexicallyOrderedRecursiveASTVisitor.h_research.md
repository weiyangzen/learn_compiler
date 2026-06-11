# Research: sources/llvm-project/clang/include/clang/AST/LexicallyOrderedRecursiveASTVisitor.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/LexicallyOrderedRecursiveASTVisitor.h`
- Purpose: provides a `RecursiveASTVisitor` variant that preserves lexical declaration order for cases where normal AST ownership/traversal order does not.
- Important symbols: overrides `TraverseObjCImplementationDecl`, `TraverseObjCCategoryImplDecl`, and `TraverseDeclContextHelper`; tracks `LexicallyNestedDeclarations` gathered after an Objective-C implementation but lexically inside it; offers `getStmtChildren(CXXOperatorCallExpr*)` that swaps operator/operand order for lexical visitation.
- Dependencies/configuration: built on `RecursiveASTVisitor` and `SourceManager::isBeforeInTranslationUnit`. Uses `SmallVector` only for temporarily gathered nested decls.
- Integration role: fixes traversal semantics for tools that depend on source order, especially around Objective-C implementations whose contained non-ObjC decls are stored outside the implementation AST subtree.
- Risks: the current implementation does not fully interleave gathered nested declarations with declarations physically stored inside the implementation; it only preserves lexical parentage, not perfect lexical ordering. Post-order traversal is explicitly unsupported.
- Study notes: this is a policy adapter, not a new traversal framework. The ObjC implementation case is the motivating example and the main thing to test mentally.
