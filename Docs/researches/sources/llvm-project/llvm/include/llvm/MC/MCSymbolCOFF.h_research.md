# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolCOFF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolCOFF.h`
COFF symbol subclass adds `Type` plus packed flags for storage class, SafeSEH, and weak-external characteristics. It is a thin format adapter over `MCSymbol`; study it mainly for how generic `Flags` bits are repurposed into COFF symbol-table fields.
