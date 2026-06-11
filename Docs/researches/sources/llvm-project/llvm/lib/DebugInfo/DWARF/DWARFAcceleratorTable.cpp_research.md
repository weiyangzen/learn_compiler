# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFAcceleratorTable.cpp

Source group: `group-006322-b0d3227dbd7e`
Grouped report: `Docs/researches/groups/group-006322-b0d3227dbd7e_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFAcceleratorTable.cpp`

- Purpose: implements parsing, dumping, and lookup for two DWARF accelerator formats: Apple accelerator tables (`AppleAcceleratorTable`) and DWARF v5 `.debug_names` (`DWARFDebugNames`).
- Important symbols:
  - `AppleAcceleratorTable::extract()` parses header, atom descriptors, and fixed-size hash entry layout; rejects unsupported atom forms via `dwarf::getFixedFormByteSize`.
  - `validateForms()` enforces expected form classes for key Apple atoms like `DW_ATOM_die_offset` and `DW_ATOM_die_tag`.
  - `equal_range(StringRef)` and iterator types (`Iterator`, `SameNameIterator`) implement hash-bucket lookup and sequential entry traversal.
  - `DWARFDebugNames::Header::extract()`, `NameIndex::extract()`, `extractAbbrev()`, `getEntry()` parse `.debug_names` units, abbreviation tables, and entries.
  - Helper utilities `getObjCNamesIfSelector()` and `StripTemplateParameters()` normalize symbol names for higher-level lookup use.
- Dependencies/configuration:
  - Heavy use of `DWARFDataExtractor`, `DWARFFormValue`, `dwarf::*` enums/helpers, `djbHash` / `caseFoldingDjbHash`, and `ScopedPrinter`.
  - Relies on `FormParams` carrying DWARF version/format when decoding forms.
  - Uses relocation-aware reads for string offsets and CU/TU offsets.
- Integration role:
  - Backing implementation for `DWARFContext::getApple*()` and `getDebugNames()`.
  - Feeds name-based symbol lookup, dump output, parent-entry navigation, CU/TU association, and accelerator-table verification paths elsewhere in the DWARF stack.
- Risks:
  - Parsing is boundary-sensitive; several loops depend on sentinel entries and exact size math.
  - Apple table decoding assumes fixed-size forms in hash data; unsupported or malformed forms abort extraction.
  - `.debug_names` logic mixes one-based bucket/hash tables with zero-based containers; off-by-one mistakes are easy here.
  - Some malformed inputs are tolerated by consuming errors and returning empty results, which can hide corruption during non-verbose use.
- Study notes:
  - Read in layers: Apple header/atoms -> bucket/hash/offset tables -> `Entry` lookup helpers.
  - For `.debug_names`, track computed bases from `findDebugNamesOffsets()` first; most later accessors are simple offset arithmetic atop that layout.
  - Iterator behavior is central: lookup returns ranges over serialized entry lists, not prebuilt indexes.
