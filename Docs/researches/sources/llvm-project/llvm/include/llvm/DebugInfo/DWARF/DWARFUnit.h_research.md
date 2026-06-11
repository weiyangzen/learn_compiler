# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFUnit.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFUnit.h`
- Purpose: central per-unit model covering header parsing, DIE storage, abbrev/string/range/location access, DWO linkage, address maps, and unit-scoped queries.
- Important symbols/config: `DWARFUnitHeader` parses DWARF32/64 metadata, unit type, DWO id, and type-unit fields; `DWARFUnitVector` owns multi-section collections and lazy parsing; `DWARFUnit` itself manages `DieArray`, `LocTable`, range/location bases, string-offset contributions, address-to-DIE maps, and DWO/skeleton linkage.
- Dependencies/integration/risk: this is the heart of the subsystem beneath `DWARFContext` and `DWARFDie`; major study risks are lazy extraction (`extractDIEsIfNeeded`), split-DWARF cross-linking, v5 string/range/location table variants, and index-driven DWP contributions.
