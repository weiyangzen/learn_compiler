# Research: sources/llvm-project/bolt/lib/Core/DebugNames.cpp

## Purpose

This file builds a rewritten DWARF v5 `.debug_names` accelerator table. It filters DIEs that should be indexed, resolves names directly or through specification/abstract-origin references, tracks CU/TU indexes for normal and split-DWARF units, computes buckets and abbreviations, and serializes the final table.

## Important APIs and Data Structures

- `DWARF5AcceleratorTable` owns buffers for the final table, string/index area, entries, and augmentation string.
- `setCurrentUnit` records the current unit offset and patches skeleton CU offsets for split-DWARF DWO IDs.
- `addUnit` populates `CUList`, `LocalTUList`, `ForeignTUList`, `TUHashToIndexMap`, and `CUOffsetsToPatch`.
- `addAccelTableEntry` is the main DIE ingestion API used by `DIEBuilder`.
- `canGenerateEntryWithCrossCUReference` tells `DIEBuilder` when to record cross-CU DIE references.
- `Entries` maps names to hash data containing string offsets, case-folded DJB hashes, and `BOLTDWARF5AccelTableData` values.
- `populateAbbrevsMap`, `writeEntries`, and `emitAccelTable` create abbrev forms, entry payloads, parent patches, buckets, hashes, offsets, and header.

## Control Flow

Construction decides whether a table is needed from the explicit creation flag or an existing section. For split-DWARF inputs, it preloads `.debug_str` into a hash-to-offset cache so DWO names can refer to main-binary strings. During DIE traversal, `addAccelTableEntry` filters by tag and attributes, lazily adds the current unit to CU/TU lists, emits linkage-name and regular-name entries, and falls back to following `DW_AT_abstract_origin` or `DW_AT_specification` for inherited names.

Final emission computes bucket count from unique hashes, sorts bucket contents and per-name values, chooses compact forms for CU/TU indexes, builds abbrev records based on each entry's required attributes, writes entries with placeholder parent offsets, patches parent offsets after all entries are placed, and serializes the header plus lists, buckets, hashes, string offsets, entry offsets, abbrevs, entries, and `"BOLT"` augmentation string.

## Dependencies

The file depends on `BinaryContext`, `DebugStrWriter`, LLVM DWARF unit/type-unit APIs, `DWARFExpression` for variable-location filtering, endian writers, LEB128 utilities, and DWARF accelerator table conventions. It assumes DWARF version 5 when creating entries.

## Integration Points

`DIEBuilder::populateDebugNamesTable` calls `addAccelTableEntry` after DIE offsets have been finalized. Cross-CU DIEs recorded by `DIEBuilder` are used when `DW_FORM_ref_addr` specification/origin chains must be followed. `DebugStrWriter` receives new strings when anonymous namespace names or DWO names are not already present in the main string section. The final buffer produced by `emitAccelTable` is consumed by the debug-info emission path.

## Risks

The split-DWARF string cache is keyed only by `hash_value(StringRef)`, so collisions are warned about but still make name-offset reuse risky. Parent entries are tracked by pointer identity and patched later; missing parent offsets produce warnings and can reduce debugger navigation quality. Variable inclusion depends on parsing location expressions and only includes variables with address-index or TLS-related operations. `CUOffsetsToPatch` uses a sentinel for skeleton offsets until skeleton units are processed, so unit processing order matters.

## Test and Build Signals

Build signals include successful compilation against LLVM's DWARF v5 forms and accelerator-table data structures. Tests should cover named and anonymous namespaces, declarations that must be skipped, variables with and without qualifying location expressions, subprograms whose names are inherited through abstract origins/specifications, local and foreign type units, split-DWARF DWO ID patching, parent-chain encoding, and deterministic bucket/abbrev ordering.
