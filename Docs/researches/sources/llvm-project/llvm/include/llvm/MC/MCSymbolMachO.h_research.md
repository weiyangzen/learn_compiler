# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolMachO.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolMachO.h`
Mach-O symbol repacks generic flags as `n_desc`-style state: reference type, Thumb/no-dead-strip/weak/symbol-resolver/alt-entry/cold, plus common-alignment encoding when serializing flags. Important study point is `isSymbolLinkerVisible()` for temp labels and `getEncodedFlags()` which can `report_fatal_error` on invalid common alignment, making serialization stricter than simple storage.
