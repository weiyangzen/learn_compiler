# Research: sources/llvm-project/clang/tools/libclang/CXComment.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CXComment.cpp`
- Purpose: implements libclang APIs for traversing parsed comment ASTs and rendering comments/HTML/XML.
- Important symbols: `clang_Cursor_getParsedComment`, many `clang_Comment_*` accessors, and rendering helpers `clang_HTMLTagComment_getAsString`, `clang_FullComment_getAsHTML`, `clang_FullComment_getAsXML`.
- Dependencies: Clang comment AST classes (`Comment`, `TextComment`, `FullComment`, etc.), `CommentToXMLConverter`, cursor/TU helpers, `CXString`.
- Integration role: exposes documentation comments as structured nodes rather than raw text, and lazily attaches a `CommentToXMLConverter` to the translation unit for serialization.
- Risks: nearly every accessor returns null/empty for mismatched node kinds, so callers must branch carefully; conversion helpers mutate TU-owned `CommentToXML` cache and rely on TU validity.
- Study notes: the code is mostly a straightforward enum/class mapping layer; `clang_Cursor_getParsedComment` is the main bridge from declarations into comment AST.
