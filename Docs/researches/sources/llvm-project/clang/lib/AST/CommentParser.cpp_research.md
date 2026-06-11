# Research: sources/llvm-project/clang/lib/AST/CommentParser.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CommentParser.cpp`

Purpose: builds the structured comment AST from lexer tokens, including paragraphs, block commands, inline commands, HTML tags, and verbatim constructs, with limited text retokenization for command arguments.

Important symbols/configuration:
- `TextTokenRetokenizer` re-slices consecutive `tok::text` tokens to parse words, types, delimited direction args, and `\par` headings.
- `Parser::parseBlockCommand`, `parseInlineCommand`, `parseHTMLStartTag`, `parseHTMLEndTag`, `parseParagraphOrBlockCommand`, `parseVerbatimBlock`, `parseVerbatimLine`, `parseFullComment` define the grammar.
- Argument parsing distinguishes generic words, throw/type arguments, and `\par` heading text.
- Uses `Sema` builder callbacks (`actOn...`) rather than constructing AST nodes directly.

Dependencies:
- Depends on `CommentLexer`, `Comment.h`, `CommentCommandTraits`, `CommentSema`, and diagnostics.
- Uses `SourceManager` for line-sensitive HTML-tag diagnostics.

Integration role:
- Middle stage between tokenization and semantic validation/AST finalization.
- Retokenization allows command-argument parsing without complicating the lexer.

Risks:
- Grammar is permissive and recovers by stopping paragraphs or skipping malformed HTML attribute sequences.
- `TextTokenRetokenizer` has manual buffer/putback logic; off-by-one mistakes here would be subtle.
- Paragraph/block-command boundary behavior is tightly coupled to newline synthesis and lexer token shapes.

Study notes:
- The parser is builder-oriented: almost every successful parse action delegates node creation/validation to `Sema`.
- `parseParagraphOrBlockCommand` is the main control-flow hub for ordinary comment content.
