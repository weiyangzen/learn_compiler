# Research: sources/llvm-project/clang/test/CodeGen/2005-02-20-AggregateSAVEEXPR.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-02-20-AggregateSAVEEXPR.c`
Purpose: compile-only regression for converting `__complex float` to `creal(_Complex double)`. Key function is `foo(__complex float c) { return creal(c); }`; risk is save-expression/type conversion handling.
