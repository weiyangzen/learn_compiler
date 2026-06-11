# Research: sources/llvm-project/clang/include/clang/AST/CommentVisitor.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentVisitor.h`
- Purpose: provides CRTP visitors for traversing `Comment` AST hierarchies.
- Important symbols: `CommentVisitorBase`, `visit(PTR(Comment))` switch over `CommentKind`, fallback-generated `visitSubclass` methods via `CommentNodes.inc`, and `CommentVisitor` / `ConstCommentVisitor`.
- Dependencies: `Comment.h`, LLVM pointer utilities, `llvm_unreachable`.
- Integration role: standard traversal adapter for renderers, analyzers, and transformations over comment AST nodes.
- Risks: missing overrides silently fall back to parent handlers; default `visitComment` returns default-constructed `RetTy`; unknown kinds abort.
- Study notes: the pointer-policy template avoids duplicating const and non-const visitor logic.
