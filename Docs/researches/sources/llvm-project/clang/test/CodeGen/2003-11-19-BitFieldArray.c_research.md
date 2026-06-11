# Research: sources/llvm-project/clang/test/CodeGen/2003-11-19-BitFieldArray.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-19-BitFieldArray.c`
Purpose: layout/access regression where a normal array member precedes a bitfield. Key access is `channel->partial_write_buf[0];`; integration is struct indexing across bitfields.
