# Research: sources/llvm-project/bolt/include/bolt/Core/DebugNames.h

## Purpose
`DebugNames.h` declares support for generating the DWARF5 `.debug_names` accelerator table in BOLT output. It adapts LLVM accelerator-table data to BOLT's rewritten DIE offsets, compile/type unit lists, split-DWARF IDs, parent-chain metadata, and string storage.

## Important APIs and Data Structures
`BOLTDWARF5AccelTableData` extends `DWARF5AccelTableData` with a second unit ID and an `IsParentRoot` flag. It exposes DIE offset, tag, unit ID, TU status, parent-root state, second unit ID, and a patch offset.

`DWARF5AcceleratorTable` owns table construction. Public methods include `addAccelTableEntry`, `setCurrentUnit`, `emitAccelTable`, `isCreated`, `releaseBuffer`, `addCrossCUDie`, and `canGenerateEntryWithCrossCUReference`. Internally it stores CU, local TU, and foreign TU lists; string-to-entry maps; bucket/hash data; abbreviation uniquing sets; output buffers; DWO/CU offset patch maps; entry-relative offsets; and cross-CU DIEs.

## Control Flow
Clients set the current unit, then add entries while DIEs are being cloned or finalized. Entries are grouped by name and hash through `HashData`, units are categorized into CU/local-TU/foreign-TU lists, and abbreviations are uniqued. Emission finalizes bucket counts, writes entries and abbreviations, emits CU/TU lists, hash buckets, string offsets, entry offsets, data, and BOLT augmentation information. Cross-CU DIEs can be recorded before full DIE construction and later considered for accelerator entries.

## Dependencies
The header depends on `DebugData.h`, LLVM `AccelTable`, DWARF forms/tags via included debug headers, `BinaryContext`, `DebugStrWriter`, `DIE`, `DWARFUnit`, `DenseMap`, `MapVector`, `StringMap`, and BOLT debug buffers.

## Integration Points
`DIEBuilder` holds a `DWARF5AcceleratorTable` reference and populates it while constructing and finalizing DIEs. `DebugStrWriter` supplies strings. Output section code consumes `releaseBuffer()` when writing `.debug_names`. Cross-CU reference handling connects this file to DIE reference cloning.

## Risks
The accelerator table must match final rewritten DIE offsets, unit indices, and TU hashes. Incorrect CU/TU categorization or DWO ID handling can make lookups fail in debuggers. Parent-chain and cross-CU entries may be generated while DIEs are incomplete, so tag-only eligibility checks must stay conservative. Patch-offset bookkeeping is sensitive to emission order and table layout.

## Test and Build Signals
Signals include `.debug_names` tests, split-DWARF/type-unit tests, `llvm-dwarfdump --debug-names`, debugger name lookup, and BOLT runs that rewrite debug info. Build failures would likely follow LLVM accelerator-table API changes or `DebugNamesAbbrev` layout changes.
