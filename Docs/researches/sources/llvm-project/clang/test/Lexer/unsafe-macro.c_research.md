# Research: sources/llvm-project/clang/test/Lexer/unsafe-macro.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/unsafe-macro.c`
- Purpose/integration: checks that `-Wrestrict-expansion` honors unsafe-macro annotations imported from headers without producing unexpected usesite warnings here.
- Risks/study notes: depends on `Inputs/unsafe-macro*.h`; integration point is macro metadata carried from header annotations into conditional expansion.
