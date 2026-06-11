# Research: sources/llvm-project/clang/unittests/AST/CommentParser.cpp

Source group: `group-006105-e3ee82c7a4a7`
Grouped report: `Docs/researches/groups/group-006105-e3ee82c7a4a7_research.md`

## `sources/llvm-project/clang/unittests/AST/CommentParser.cpp`
- Purpose: parser-level regression suite for documentation comment AST construction.
- Important symbols: fixture `CommentParserTest`, `parseString`, many assertion helpers (`HasChildCount`, `GetChildAt`, `HasBlockCommandAt`, `HasParamCommandAt`, `HasHTMLStartTagAt`, `HasVerbatimBlockAt`, etc.).
- Coverage: paragraph splitting, block commands, `\param`/`\tparam`, inline commands, HTML tags, verbatim blocks/lines, deprecated/throws/par commands, and template-like argument parsing in command arguments.
- Dependencies/integration: stacks `comments::Lexer`, `Sema`, and `Parser` to produce `FullComment` trees; helper assertions inspect concrete node subclasses like `ParagraphComment`, `BlockCommandComment`, `ParamCommandComment`, and `HTMLStartTagComment`.
- Risks/study notes: `MY_DEBUG` is set to `true`, so every parse dumps source and AST to `llvm::errs()`; that is a visible testing-side effect and an important clue if output is noisy.
