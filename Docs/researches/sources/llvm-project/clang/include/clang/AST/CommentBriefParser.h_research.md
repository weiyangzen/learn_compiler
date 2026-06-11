# Research: sources/llvm-project/clang/include/clang/AST/CommentBriefParser.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentBriefParser.h`
- Purpose: declares a lightweight parser that extracts a “brief description” from a comment token stream.
- Important symbols: `BriefParser`, constructor taking `Lexer` and `CommandTraits`, `Parse()`, and internal `ConsumeToken()`/`Tok`.
- Dependencies: `CommentLexer.h` and indirectly command metadata for deciding which commands count as brief/returns-like.
- Integration role: a cheaper alternative to full AST construction when callers only need summary text.
- Risks: it is intentionally heuristic, not a full parser; correctness depends on token classification from the lexer and command traits.
- Study notes: the documented priority order is `\brief`/`\short`, then first paragraph, then `\result`/`\return`/`\returns`.
