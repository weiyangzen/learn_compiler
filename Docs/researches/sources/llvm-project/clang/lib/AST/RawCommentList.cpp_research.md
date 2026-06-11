# Research: sources/llvm-project/clang/lib/AST/RawCommentList.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/RawCommentList.cpp`
- Purpose: classifies, stores, merges, parses, and reformats raw source comments for Clang’s documentation-comment system.
- Important symbols: `RawComment::RawComment`, `getCommentKind`, `RawCommentList::addComment`, `RawComment::extractBriefText`, `RawComment::parse`, `getFormattedText`, and `getFormattedLines`.
- Comment classification: distinguishes Doxygen/JavaDoc/Qt/doc BCPL comments from ordinary comments, tracks trailing vs almost-trailing status, and optionally treats ordinary comments as interesting when `CommentOptions::ParseAllComments` is enabled.
- Merge behavior: adjacent comments in the same file are merged only when separated by whitespace and at most one newline; trailing/non-trailing merging has extra same-column restrictions to avoid binding the wrong declaration.
- Integration role: hooks into `ASTContext` comment parsing through `comments::Lexer`, `BriefParser`, `Parser`, and `Sema`; provides cached line/offset helpers for later attachment logic.
- Formatting path: token-based relexing strips common indentation, preserves per-line text, and avoids duplicate blank line emission around block-comment newline artifacts.
- Risks/study notes: heuristics around “trailing” comments and merging are source-layout sensitive; raw text extraction assumes begin/end are in the same file; lazy caches (`RawText`, brief text, line/offset maps) matter for performance and correctness.
