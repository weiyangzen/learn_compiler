# Research: sources/llvm-project/clang/test/Lexer/multi-char-constants.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/multi-char-constants.c`
- Purpose/integration: confirms warnings for multi-character character constants like `'ab'` and `'abcd'` under pedantic mode.
- Risks/study notes: simple but important lexer/parser boundary case, especially for warning class `-Wfour-char-constants`.
