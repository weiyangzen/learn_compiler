# Research: sources/llvm-project/clang/test/Sema/attr-external-source-symbol.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-external-source-symbol.c`
Purpose: validates clause parsing for `external_source_symbol` in GNU and C++11 spellings. Important cases cover 1/2/3/4/5-clause forms, duplicate `generated_declaration`, zero-argument rejection, and misuse on an unnamed block declaration. Integration role: regression coverage for cross-language symbol provenance metadata used by importers like Swift. Study note: this file mainly tests parser bookkeeping, not semantic consumers.
