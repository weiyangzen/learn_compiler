# Research: sources/llvm-project/clang/test/Lexer/unknown-char.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/unknown-char.c`
- Purpose/integration: ensures backticks in preprocessing do not spuriously diagnose in this context.
- Risks/study notes: tiny regression guard for “unknown character” handling in raw lexing/E mode.
