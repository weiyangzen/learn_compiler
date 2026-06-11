# Research: sources/llvm-project/clang/test/Sema/gcc_ms_struct.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/gcc_ms_struct.c`
Purpose: validates incompatibility between `gcc_struct` and `ms_struct` attributes and their interaction with `#pragma ms_struct`. Important symbols/config: Windows GNU triple, anonymous structs with conflicting attributes, pragma on/off, and override case `t3`; integration role is record-layout attribute conflict checking; risk/study note: attribute-vs-pragma precedence is explicitly tested.
