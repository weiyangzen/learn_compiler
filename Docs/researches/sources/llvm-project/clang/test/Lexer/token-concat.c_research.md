# Research: sources/llvm-project/clang/test/Lexer/token-concat.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/token-concat.c`
- Purpose/integration: preprocessor regression that token output preserves sequences like `IDENT.2` and macro-expanded `.*` without accidental retokenization.
- Risks/study notes: protects against token concatenation bugs at the lexer/output boundary.
