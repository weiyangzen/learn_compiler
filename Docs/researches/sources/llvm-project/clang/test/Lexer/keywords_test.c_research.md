# Research: sources/llvm-project/clang/test/Lexer/keywords_test.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/keywords_test.c`
- Purpose/integration: checks keyword classification in C modes using `__is_identifier`, `_Static_assert`, and option combinations such as `-fgnu-keywords`, `-fms-extensions`, and `-fdeclspec`.
- Risks/study notes: covers both current-keyword status and future-compat warnings (`-Wc99-compat`, `-Wc2x-compat`); important because keyword tables vary by language mode and extension flags.
