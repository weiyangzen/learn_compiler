# Research: sources/llvm-project/clang/test/Lexer/msdos-cpm-eof.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/msdos-cpm-eof.c`
- Purpose/integration: verifies Ctrl-Z (`0x1A`) end-of-file handling and Microsoft-extension warning under `-fms-extensions -Wmicrosoft`.
- Risks/study notes: locks down legacy source-termination behavior; important because the lexer must stop before trailing garbage.
