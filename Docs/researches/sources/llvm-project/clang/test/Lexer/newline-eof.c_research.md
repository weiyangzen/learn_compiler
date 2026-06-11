# Research: sources/llvm-project/clang/test/Lexer/newline-eof.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/newline-eof.c`
- Purpose/integration: verifies missing-final-newline diagnostics under `-Wnewline-eof`, while also asserting no pedantic diagnostic in modernized standards behavior.
- Risks/study notes: key point is standards evolution: file-end newline absence should only trigger the dedicated warning, not pedantic mode failures.
