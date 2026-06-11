# Research: sources/llvm-project/clang/test/CodeGen/2002-03-11-LargeCharInString.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-03-11-LargeCharInString.c`
Purpose: regression for non-ASCII escape emission in string literals. Key code is `strcmp(X, "\037\213");`; integration is compile-only; risk is wrong IR byte encoding/sign-extension.
