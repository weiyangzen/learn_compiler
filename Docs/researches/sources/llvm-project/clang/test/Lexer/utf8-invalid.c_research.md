# Research: sources/llvm-project/clang/test/Lexer/utf8-invalid.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/utf8-invalid.c`
- Purpose/integration: ensures invalid UTF-8 in source produces diagnostics in normal lexing but not in skipped regions or certain preprocessor-directive contexts.
- Risks/study notes: documents selective validation policy: raw lexing in inactive blocks is intentionally laxer.
