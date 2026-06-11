# Research: sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiff.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/ASTDiff/ASTDiff.h`
- Public API for AST differencing based on GumTree-style matching; defines change kinds, syntax tree node representation, comparison options, and the `ASTDiff` matcher.
- `Node` stores topology metadata (`Parent`, descendants, depth/height, children) plus `DynTypedNode` and final `ChangeKind`; `SyntaxTree` owns an internal implementation and supports traversal, node value serialization, and source-offset queries.
- Integration/risk: matching policy is configurable through `ComparisonOptions`; public API hides heavy logic in `Impl`, so consumers depend on stable node IDs and mapping semantics rather than algorithm internals.
