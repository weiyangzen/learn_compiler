# Research: sources/llvm-project/clang/test/CodeGen/2007-02-07-AddrLabel.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-02-07-AddrLabel.c`
Purpose: regression for address-of-label and indirect goto. Important code is `ptr = &&label; goto *ptr;`; integration is GNU computed-goto lowering.
