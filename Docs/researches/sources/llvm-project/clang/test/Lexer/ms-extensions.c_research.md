# Research: sources/llvm-project/clang/test/Lexer/ms-extensions.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/ms-extensions.c`
- Purpose/integration: lexer test for Microsoft integer suffixes (`i8`, `ui64`, `ui128`), GNU imaginary constants, and backslash-newline corner cases under `-fms-extensions` / `-fms-compatibility`.
- Risks/study notes: mixes accepted and rejected suffix combinations, plus width-dependent `__int128` diagnostics; high-value file for literal-suffix parsing rules.
