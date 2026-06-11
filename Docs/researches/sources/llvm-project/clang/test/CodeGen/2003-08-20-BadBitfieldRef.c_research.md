# Research: sources/llvm-project/clang/test/CodeGen/2003-08-20-BadBitfieldRef.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-20-BadBitfieldRef.c`
Purpose: compile-only regression for short-circuit comparison on pointer-indexed chars. Key code is `ap[1] == '-' && ap[2] == 0;`; comments imply prior codegen issue despite no bitfield in visible source.
