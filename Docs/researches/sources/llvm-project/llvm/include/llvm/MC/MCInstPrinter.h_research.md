# Research: sources/llvm-project/llvm/include/llvm/MC/MCInstPrinter.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInstPrinter.h`
- Purpose and key symbols: abstract target assembly printer with formatting controls (`UseMarkup`, `UseColor`, `PrintAliases`, `PrintImmHex`, `PrintHexStyle`, `PrintBranchImmAsAddress`, `SymbolizeOperands`), RAII helper `WithMarkup`, and required virtuals `getMnemonic`/`printInst`. Also defines alias-matching table shapes: `PatternsForOpcode`, `AliasPattern`, `AliasPatternCond`, `AliasMatchingData`.
- Integration, risks, study notes: depends on `MCAsmInfo`, `MCInstrInfo`, `MCRegisterInfo`, optional `MCInstrAnalysis`, and `MCSubtargetInfo`; this is the bridge from `MCInst` to target syntax and tablegen-generated alias logic. Study the alias condition kinds and printer state flags together, because formatting behavior and mnemonic selection are both driven here.
