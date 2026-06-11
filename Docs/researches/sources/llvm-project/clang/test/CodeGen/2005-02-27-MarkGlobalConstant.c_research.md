# Research: sources/llvm-project/clang/test/CodeGen/2005-02-27-MarkGlobalConstant.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-02-27-MarkGlobalConstant.c`
Purpose: ensures synthetic globals for large string initializers are marked constant. Key local `char Blah[] = "...";` and `bar(Blah);`; integration is literal hoisting attributes.
