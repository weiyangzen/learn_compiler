# Research: sources/llvm-project/clang/lib/Format/FormatTokenLexer.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/FormatTokenLexer.h`
Purpose: declares the formatter lexer and its state machine.

Important symbols/configuration:
- `LexerState { NORMAL, TEMPLATE_STRING, TOKEN_STASHED }`: tracks nested JS template parsing and split `<<`/`>>` handling.
- `FormatTokenLexer` constructor takes source context, starting column, `FormatStyle`, encoding, allocator, and identifier table.
- Internal config caches:
  - `Macros` maps configured identifiers to semantic `TokenType`.
  - `MacrosSkippedByRemoveParentheses`, `TemplateNames`, `TypeNames`, `VariableTemplates`.
  - regex members for format-off and macro block begin/end.
  - `VerilogProtectedBlock` flag.
  - static `CSharpAttributeTargets`.

Dependencies:
- `Encoding.h`, `FormatToken.h`, LLVM map/set containers, clang lexer infrastructure.

Integration role:
- Public entrypoint for converting a file into `ArrayRef<FormatToken *>`.
- Exposes `getKeywords()` so later passes can reuse the same `AdditionalKeywords` table.

Risks:
- Interface exposes many language-specific private helpers, reflecting high complexity in one class.
- Stateful members (`StateStack`, `Column`, `FirstInLineIndex`, `FormattingDisabled`) mean reuse assumptions must stay strict.

Study notes:
- Header shows the lexer’s responsibilities clearly: raw lexing, token merging, language repairs, macro/style tagging.
