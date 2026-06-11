# Research: sources/llvm-project/clang/include/clang/Index/CommentToXML.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/CommentToXML.h`
- Purpose: converter API for turning parsed doc comments into HTML/XML/text fragments for indexing/documentation consumers.
- Important symbols: `CommentToXMLConverter` with `convertCommentToHTML`, `convertHTMLTagNodeToText`, and `convertCommentToXML`.
- Dependencies/integration/risk/study notes: depends on comment AST nodes and `ASTContext`; this is a formatting/export layer, not parsing logic. Useful for studying how documentation comments become indexable serialized content.
