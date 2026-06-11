# Research: sources/llvm-project/clang/test/CodeGen/2004-03-07-ExternalConstant.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-03-07-ExternalConstant.c`
Purpose: checks external `const` arrays are still marked constant in LLVM. Key symbols are `extern const int a[];` and `return a[0];`; integration is global attribute emission.
