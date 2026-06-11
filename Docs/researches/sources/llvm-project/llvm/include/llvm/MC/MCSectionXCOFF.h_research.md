# Research: sources/llvm-project/llvm/include/llvm/MC/MCSectionXCOFF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionXCOFF.h`
XCOFF `MCSection` represents csects and DWARF sections with optional `CsectProperties`, a required qualified-name symbol, symbol-table rename support, optional DWARF subtype flags, multi-symbol allowance, remembered `SectionKind`, and format-specific default alignments. Constructor logic is important: virtuality depends on XCOFF symbol/storage type, `QualName` is bound back to the section, and default alignment differs for program code vs others; risk is dual-mode behavior (`isCsect()` vs `isDwarfSect()`) with many accessors valid only for one mode.
