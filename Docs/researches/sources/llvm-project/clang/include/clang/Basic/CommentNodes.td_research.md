# Research: sources/llvm-project/clang/include/clang/Basic/CommentNodes.td

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/CommentNodes.td`
TableGen description of the comment AST hierarchy. `CommentNode` records parentage and abstractness, then enumerates inline content, block content, HTML tags, verbatim blocks/lines, and `FullComment`. It depends on `ASTNode.td` and is likely used to generate comment AST node metadata or visitors parallel to the main AST generation patterns. Study note: it mirrors the structure of parsed documentation comments, so it is useful for understanding how Clang models Doxygen-like comment trees.
