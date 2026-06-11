# Research: sources/llvm-project/clang/test/Parser/compound-token-split.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/compound-token-split.cpp`
Purpose: warning test for compound tokens whose opening/closing pieces come from different macro-expansion or whitespace contexts. It covers statement expressions `({ ... })`, attributes `[[...]]`, pointer-to-member `::*`, and use after `-frewrite-includes`. Integration role is lexer/preprocessor-origin tracking for token-pair diagnostics.
