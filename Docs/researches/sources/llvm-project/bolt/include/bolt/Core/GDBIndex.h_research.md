# Research: sources/llvm-project/bolt/include/bolt/Core/GDBIndex.h

## Purpose
`GDBIndex.h` declares BOLT support for updating the `.gdb_index` debug accelerator section after compile-unit offsets, address ranges, and type-unit entries have changed during binary rewriting.

## Important APIs and Data Structures
`GDBIndex` owns a `BinaryContext` reference and a vector of `GDBIndexTUEntry` records. Each type-unit entry contains the unit offset, type hash, and type DIE relative offset. Public APIs include `addGDBTypeUnitEntry`, `updateGdbIndexSection`, `getGDBIndexTUEntryVector`, and `sortGDBIndexTUEntryVector`. `GDBIndexMutex` protects shared updates.

## Control Flow
During debug-info processing, type-unit entries are added if `.gdb_index` exists. Before rewriting the index section, entries can be sorted by descending type hash. `updateGdbIndexSection` receives the old-to-new CU map, number of CUs, and `.debug_aranges` writer data, then updates the section to reflect rewritten debug layout.

## Dependencies
The header includes `BinaryContext.h` and uses `CUOffsetMap` and `DebugARangesSectionWriter` from debug data declarations made visible through that include graph. It also uses LLVM `stable_sort` and standard vectors/mutexes.

## Integration Points
This class integrates with DWARF type-unit rewriting, `.debug_aranges` emission, and final debug section replacement. It is part of the older GDB accelerator path, complementary to DWARF5 `.debug_names`.

## Risks
The `.gdb_index` format is tightly coupled to CU offsets, address ranges, and type hashes. Incorrect sorting or stale CU maps can make GDB lookups fail. The presence check in `addGDBTypeUnitEntry` implies callers may add entries conditionally based on input sections, so update code must handle missing index sections gracefully.

## Test and Build Signals
Signals include BOLT tests with `.gdb_index`, type units, and changed CU offsets; debugger lookup tests; and binary inspection with `readelf` or `llvm-dwarfdump`. Build issues may appear if `BinaryContext` stops exposing needed debug-section types transitively.
