# Research: sources/llvm-project/clang/lib/Tooling/ASTDiff/ASTDiff.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/ASTDiff/ASTDiff.cpp`
Purpose: implements AST differencing by building syntax trees, matching nodes top-down and bottom-up, optionally using Zhang-Shasha edit distance for small subtrees, and classifying changes as insert/delete/move/update. Important symbols: internal `Mapping`, `ASTDiff::Impl`, `SyntaxTree::Impl`, `PreorderVisitor`, `Subtree`, `ZhangShashaMatcher`, and APIs like `computeMapping`, `computeChangeKinds`, `getNodeValue`, `getSourceRangeOffsets`. Dependencies/integration: relies on AST traversal, `DynTypedNode`, source filtering (`main file`, non-macro, non-implicit specialized nodes), lexer text extraction, and configurable `ComparisonOptions`; it is the engine behind `clang::diff` tooling. Risks/study notes: matching quality depends on heuristics (`MinHeight`, `MinSimilarity`, `MaxSize`, `StopAfterTopDown`) and exclusion rules. Node value extraction is intentionally lossy/string-based, so semantic-equivalent but textually different constructs may update or fail to match.
