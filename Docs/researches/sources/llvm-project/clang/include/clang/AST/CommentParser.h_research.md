# Research: sources/llvm-project/clang/include/clang/AST/CommentParser.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentParser.h`
- Purpose: declares the full Doxygen-style parser that builds comment AST nodes via semantic actions.
- Important symbols: `Parser`, single-token lookahead `Tok`, extra pushback buffer `MoreLATokens`, specialized argument parsers (`parseParamCommandArgs`, `parseThrowCommandArgs`, `parseParCommandArgs`), and node parsers for block/inline/HTML/verbatim/full comments.
- Dependencies: `Comment.h`, `CommentLexer.h`, `CommentSema.h`, diagnostics, source manager, allocator.
- Integration role: syntax layer between tokenization and semantic validation/AST allocation.
- Risks: pushback ordering is subtle; many grammar cases depend on `CommandTraits` classification rather than token kind alone; hidden `TextTokenRetokenizer` coupling suggests secondary tokenization paths for argument parsing.
- Study notes: `isTokBlockCommand()` shows the main command classification rule, and `parseFullComment()` is the top-level entry point.
