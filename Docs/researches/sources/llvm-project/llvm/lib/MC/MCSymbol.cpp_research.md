# Research: sources/llvm-project/llvm/lib/MC/MCSymbol.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCSymbol.cpp`
- Purpose: implements the compact base symbol type; custom arena `operator new` optionally coallocates name storage, `setVariableValue` converts symbols into equated expressions, `print` handles quoted/unquoted rendering, and `AbsolutePseudoFragment` is backed by a sentinel fragment.
- Integration/risk/study notes: memory footprint is explicitly guarded by `static_assert(sizeof(MCSymbol) <= 24)`, showing this is on a hot allocation path; `isRangeRelaxable` walks fragment links to detect linker-relaxable ranges for DWARF optimization, so fragment linkage must remain intact.
