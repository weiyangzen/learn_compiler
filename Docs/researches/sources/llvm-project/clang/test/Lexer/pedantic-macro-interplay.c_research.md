# Research: sources/llvm-project/clang/test/Lexer/pedantic-macro-interplay.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/pedantic-macro-interplay.c`
- Purpose/integration: tests interaction of `-Wpedantic-macros` with pragma-based macro annotations `deprecated`, `restrict_expansion`, and `final`.
- Risks/study notes: focus is suppression correctness inside annotation pragmas and persistence of macro metadata across `#undef` / includes.
