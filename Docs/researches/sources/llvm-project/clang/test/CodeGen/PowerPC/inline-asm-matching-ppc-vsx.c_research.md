# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-ppc-vsx.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-ppc-vsx.c`
This is a VSX inline-asm clobber test across Linux and AIX, 32- and 64-bit PPC. `testVSX` uses clobber `"vs32"` and checks that it becomes `~{vs32}` in the IR asm constraint string. It depends on `+vsx` and `pwr9`; the main risk is backend/frontend disagreement on VSX register naming in clobber lists.
