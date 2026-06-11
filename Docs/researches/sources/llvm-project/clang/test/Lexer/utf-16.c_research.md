# Research: sources/llvm-project/clang/test/Lexer/utf-16.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/utf-16.c`
- Purpose/integration: verifies that including a UTF-16 BOM source emits a clear encoding error.
- Risks/study notes: important front-end UX regression; encoding detection must fail early and specifically.
