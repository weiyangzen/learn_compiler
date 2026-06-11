# Research: sources/llvm-project/clang/test/Parser/diag-crash.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/diag-crash.c`
- Purpose: regression preventing a parser diagnostic from corrupting later preprocessor diagnostics.
- Key details: malformed bit-field/top-level declarator followed by stray `#endif` should emit both the parser and preprocessor errors cleanly.
- Integration/risk/study notes: strictly recovery/crash resistance.
