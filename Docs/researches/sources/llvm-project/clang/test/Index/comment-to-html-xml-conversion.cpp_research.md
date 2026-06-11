# Research: sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion.cpp`
Purpose: exhaustive libclang comment-conversion regression covering `FullCommentAsHTML`, `FullCommentAsXML`, and `CommentAST` for Doxygen-style commands, raw HTML, entities, malformed HTML, many declaration kinds, inheritance fallback, `\todo`, and exception tags, with direct-source and PCH paths both exercised. Dependencies/integration: `%clang_cc1`, `c-index-test`, `FileCheck`, and `comment-xml-schema.rng`; this is the main behavior map for external comment serialization, and it is intentionally brittle to line numbers, USRs, escaping, command alias semantics, and XML element ordering.
