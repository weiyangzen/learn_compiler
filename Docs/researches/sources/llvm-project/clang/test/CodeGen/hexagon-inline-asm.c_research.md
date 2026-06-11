# Research: sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm.c`
Purpose: tests operand-constraint lowering for Hexagon inline asm, including HVX vector registers and special addressing constraints. Symbols are vector typedef `v64`, global `g`, and functions `foo` and `fred`; checks validate `"=q,v,v"` vector constraints and `"s"` symbolic-address handling, plus memory clobber preservation. Dependencies are Hexagon asm constraint parsing and HVX type lowering. Integration role is front-end to backend asm contract coverage.
