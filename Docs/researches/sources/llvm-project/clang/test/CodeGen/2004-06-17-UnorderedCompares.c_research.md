# Research: sources/llvm-project/clang/test/CodeGen/2004-06-17-UnorderedCompares.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-06-17-UnorderedCompares.c`
Purpose: stronger version of previous test asserting those builtins lower without function calls. Important config is `CHECK-NOT: call`; integration is direct IR compare generation.
