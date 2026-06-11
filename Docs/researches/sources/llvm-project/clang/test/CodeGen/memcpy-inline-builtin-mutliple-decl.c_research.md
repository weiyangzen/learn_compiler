# Research: sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-mutliple-decl.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-mutliple-decl.c`
Purpose: checks that Clang still synthesizes `memcpy.inline` when there are multiple forward declarations around the inline definition. Key symbols/config: mingw triple, forward decls of `memcpy`, inline body using `__builtin___memcpy_chk`, and `func` calling the synthesized inline symbol; integration role is builtin-replacement resolution coverage across redeclaration chains; risk/study note is declaration ordering is the point being protected.
