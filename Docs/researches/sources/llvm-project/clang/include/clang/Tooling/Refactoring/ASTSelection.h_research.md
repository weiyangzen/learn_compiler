# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/ASTSelection.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/ASTSelection.h`
- Defines AST-backed selection modeling for editor/refactoring operations: `SourceSelectionKind`, `SelectedASTNode`, `findSelectedASTNodes`, and `CodeRangeASTSelection`.
- `CodeRangeASTSelection` models a contiguous selection of statements within one body and provides parent hierarchy plus helpers like `isInFunctionLikeBodyOfCode()` and nearest function-like parent lookup.
- Risk/study note: returned selections reference the original `SelectedASTNode` tree and must not outlive it.
