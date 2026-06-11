# Research: sources/llvm-project/llvm/include/llvm/MC/MCValue.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCValue.h`
Small POD for a relocatable expression in canonical form `specifier(SymA - SymB + Cst)`, with helpers for absolute and symbolic construction. It is intentionally simple for use in unions and relocation paths; the main study note is that `SymB` support is target-dependent, so consumers cannot assume full subtraction semantics.
