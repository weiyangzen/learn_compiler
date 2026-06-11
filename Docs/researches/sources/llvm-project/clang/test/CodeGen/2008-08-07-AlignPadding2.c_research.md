# Research: sources/llvm-project/clang/test/CodeGen/2008-08-07-AlignPadding2.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-08-07-AlignPadding2.c`
Purpose: companion test ensuring no unnecessary padding zeroinitializers are inserted between array elements in a naturally compact case. Important symbol is `const OptionDef options[]`; study note is contrast with previous padding-heavy case.
