# Research: sources/llvm-project/clang/test/CodeGen/2003-11-26-PointerShift.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-26-PointerShift.c`
Purpose: regression for integer tests on cast pointer values. Key code is `if (2 & (unsigned long) buff) result += 1;`; integration is ptr-to-int conversion correctness.
