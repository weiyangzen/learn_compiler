# Research: sources/llvm-project/clang/include/clang/AST/ASTNodeTraverser.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTNodeTraverser.h`
Purpose: reusable traversal engine for AST dumping/inspection, parameterized by a delegate that renders or records visited nodes. Key configuration is `TraversalKind`, `Deserialize`, and `VisitLocs`, with many custom `Visit*` overloads that decide which semantic children matter for dump output. Integration role: this underpins AST dumping-style tools and depends on nearly every major AST visitor family plus generated `AttrNodeTraverse.inc`. Risks/study notes: traversal is intentionally not uniform; many node kinds short-circuit default child walking, `TK_IgnoreUnlessSpelledInSource` changes semantics substantially, and the delegate contract in the file comment is the real API boundary.
