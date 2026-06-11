# Research: sources/llvm-project/clang/include/clang/AST/CommentLexer.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentLexer.h`
- Purpose: defines the structured comment lexer and token representation.
- Important symbols: `tok::TokenKind`; `Token` with kind-specific accessors over `IntVal`/`TextPtr`; `Lexer` state machines for normal text, verbatim blocks/lines, and HTML tags; HTML entity resolution helpers.
- Dependencies: diagnostics, source management, `CommandTraits`, LLVM allocator/string utilities.
- Integration role: first stage of comment processing, converting raw comment buffers into command-aware tokens for both `BriefParser` and full `Parser`.
- Risks: token accessors rely on kind-specific `assert`s; `TextPtr` lifetime depends on source buffers or allocator-owned synthesized text; state transitions are nontrivial across BCPL/C comments, verbatim bodies, HTML tags, and `ParseCommands=false` mode.
- Study notes: `CommentEnd` excludes the trailing comment closer, line-start `*` decorations are stripped, and builtin/runtime command traits directly affect whether text becomes command tokens.
