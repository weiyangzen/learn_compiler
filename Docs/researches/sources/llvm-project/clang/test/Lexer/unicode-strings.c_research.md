# Research: sources/llvm-project/clang/test/Lexer/unicode-strings.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/unicode-strings.c`
- Purpose/integration: tests Unicode literal forms (`u8`, `u`, `U`, char16_t/char32_t) in C11 and C++11 plus compatibility warnings for older modes.
- Risks/study notes: demonstrates how literal availability and type names interact with compatibility diagnostics rather than outright parse failure.
