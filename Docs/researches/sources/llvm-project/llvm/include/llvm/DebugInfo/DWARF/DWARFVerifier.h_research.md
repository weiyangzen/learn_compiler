# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFVerifier.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFVerifier.h`
- Purpose: comprehensive DWARF consistency checker spanning abbrevs, units, references, line tables, accelerator tables, string offsets, indices, and expressions.
- Important symbols/config: `OutputCategoryAggregator` groups errors by category; `DieRangeInfo` models nested/non-overlapping range validation; public entrypoints are `handleDebugAbbrev`, `handleDebugInfo`, `handleDebugCUIndex`, `handleDebugTUIndex`, `handleDebugLine`, `handleAccelTables`, and `handleDebugStrOffsets`.
- Dependencies/integration/risk: depends on almost every higher-level DWARF type; this header is a map of subsystem invariants, especially around references, range nesting, line table uniqueness, and accelerator-table completeness.
