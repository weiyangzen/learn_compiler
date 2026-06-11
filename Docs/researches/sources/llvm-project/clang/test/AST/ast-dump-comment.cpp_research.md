# Research: sources/llvm-project/clang/test/AST/ast-dump-comment.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-comment.cpp`
Purpose: textual AST counterpart to the JSON comment test, covering the same doc-comment feature set plus more HTML tags and special commands. Important symbols are declarations like `Test_BlockCommandComment_WithArgs`, `Test_HTMLTagMultilineBCPL`, `Test_VerbatimBlockComment`, and `Test_AdditionalHTMLTags`; integration is comment parsing attached to declarations and dump rendering. Study note: this file is a good map of comment AST node kinds without JSON noise.
