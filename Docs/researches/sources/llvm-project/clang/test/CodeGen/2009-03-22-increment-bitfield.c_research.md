# Research: sources/llvm-project/clang/test/CodeGen/2009-03-22-increment-bitfield.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-03-22-increment-bitfield.c`
Purpose: optimization regression for incrementing a bitfield of a compound literal. Key code is `++(struct x {unsigned x : 2;}){3}.x;`; check expects folded `ret i32 0`.
