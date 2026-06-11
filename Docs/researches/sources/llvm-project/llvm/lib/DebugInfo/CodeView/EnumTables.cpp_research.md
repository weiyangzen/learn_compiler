# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/EnumTables.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/EnumTables.cpp`
- Purpose: defines static enum-to-name tables for a large part of the CodeView surface and exposes them through `get*Names()` helpers used by dumpers/printers.
- Important symbols: macro-generated tables for `SymbolKind`, `TypeLeafKind`, register names by CPU, source languages, symbol/type flags, CPU types, subsection kinds, calling conventions, pointer kinds, etc. `getRegisterNames(CPUType)` special-cases `ARMNT` and `ARM64`, defaulting to x86.
- Dependencies / integration / risks: tables are sourced from `.def` files and manual lists, then fed to `ScopedPrinter`/diagnostics. The main maintenance risk is enum drift: new enum members need table updates or output becomes incomplete or misleading.
