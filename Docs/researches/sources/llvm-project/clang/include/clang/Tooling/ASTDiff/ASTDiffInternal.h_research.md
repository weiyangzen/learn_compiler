# Research: sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiffInternal.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiffInternal.h`
- Minimal internal type support for AST diffing; chiefly defines `NodeId` as a preorder index wrapper with an invalid sentinel.
- `NodeId` supports increment/decrement and iterator-style dereference, so tree APIs can use raw preorder offsets efficiently.
- ABI note: this tiny type underpins indexing across the ASTDiff API, so sentinel semantics matter.
