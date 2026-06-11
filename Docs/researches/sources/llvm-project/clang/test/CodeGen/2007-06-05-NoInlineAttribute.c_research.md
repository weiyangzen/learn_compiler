# Research: sources/llvm-project/clang/test/CodeGen/2007-06-05-NoInlineAttribute.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-06-05-NoInlineAttribute.c`
Purpose: checks `__attribute__((noinline))` prevents inlining under `-O2`. Important symbols are static `bar` and caller `foo`; integration check is presence of a `call` in emitted IR.
