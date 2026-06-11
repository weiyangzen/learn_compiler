# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFUnitIndex.cpp

Source group: `group-006323-888d30c78673`
Grouped report: `Docs/researches/groups/group-006323-888d30c78673_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFUnitIndex.cpp`
- Purpose: parses DWARF package/fission unit indexes (`.debug_cu_index` / `.debug_tu_index`) across GNU v2 and DWARF5 layouts and exposes section-contribution lookup by hash or offset.
- Key symbols: `serializeSectionKind`/`deserializeSectionKind` bridge v2 vs v5 section IDs; `DWARFUnitIndex::Header::parse` handles the version-field encoding mismatch; `parseImpl` builds bucket rows, column kinds, and per-unit contributions; `getFromHash` implements spec-style probing and `getFromOffset` builds a sorted lookup cache.
- Dependencies/integration/risks: integrates directly with `DWARFUnit::addUnitsImpl` and `DWARFUnitHeader::applyIndexEntry`; correctness depends on `InfoColumn` detection and bucket-count assumptions used by the hash probe; unknown v5 section IDs are tolerated as `DW_SECT_EXT_unknown`, but missing/duplicated info columns are fatal.
