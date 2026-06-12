# Research: sources/llvm-project/bolt/include/bolt/Core/DIEBuilder.h

## Purpose
`DIEBuilder.h` declares BOLT's debug information IR builder for DWARF Debugging Information Entries. It turns `DWARFUnit` and `DWARFDie` objects from LLVM DWARF readers into mutable `DIE` trees, then finalizes offsets, abbreviations, cross-unit references, string/address references, type units, compile units, DWO units, and `.debug_names` entries for later emission.

## Important APIs and Data Structures
`DIEBuilder` is the main class. `DIEInfo` wraps a `DIE *` with DIE and unit IDs. `DWARFUnitInfo` records all constructed DIEs for one unit, including the unit DIE, unit offset/length, construction state, and an original-offset-to-DIE-ID map. `ProcessingType` separates DWARF4 type units, DWARF5 type units, and compile units. The private `State` owns unit maps, vectors of units by kind, deferred address references, deferred location-expression references, a DIE bump allocator, and parsed DIE address tracking. `LocWithReference` and `AddrReferenceInfo` preserve information that cannot be patched until final DIE offsets are known.

Public APIs include `buildTypeUnits`, `buildCompileUnits`, `buildDWOUnit`, `finish`, `generateAbbrevs`, `updateDebugNamesTable`, accessors for constructed units/DIEs, and editing helpers such as `addValue`, `replaceValue`, `deleteValue`, and `allocateDIEValue`. DWO-specific helpers update DWO name and compilation directory attributes.

## Control Flow
Construction begins by registering units, allocating DIE IDs, and walking units through `constructFromUnit` and `constructDIEFast`. Attribute cloning dispatches by form into string, reference, block, expression, address, refsig, scalar, and loclist helpers. Reference-like attributes may be resolved immediately or recorded for deferred patching. `finish` and `finalizeDIEs` assign sizes and offsets, `updateReferences` patches deferred references, and abbreviation generation assigns or uniques `DIEAbbrev` records. Debug names population is separated through `populateDebugNamesTable` and `updateDebugNamesTable`.

## Dependencies
The file depends on BOLT `BinaryContext` and `DebugNames`, LLVM `DIE`, DWARF units/dies/abbreviations/forms/expressions, `BumpPtrAllocator`, `DenseMap`, `DenseSet`, and STL containers. It forward-declares `DIEStreamer` and `DebugStrOffsetsWriter`.

## Integration Points
`DIEBuilder` is consumed by debug-info rewriting and streaming code. `DIEStreamer` is a friend, so emission code can access internal construction state. `DebugData` writers interact with it when updating address bases, string offsets, location lists, and DWO attributes. `DWARF5AcceleratorTable` receives entries generated from finalized DIEs.

## Risks
The builder relies on stable unit IDs, DIE IDs, and original DIE offsets; missed registration or duplicate parsing can misroute references. Deferred cross-CU and location-expression references are sensitive to final offset calculation order. The fallback in `getDIEInfo` emits a warning and returns the first DIE, which can mask an internal DWARF construction error. The explicit non-copyable `DWARFUnitInfo` avoids STL move/copy build failures, so changing container semantics is risky.

## Test and Build Signals
Relevant validation is likely in BOLT DWARF rewrite, split-DWARF, type-unit, DWO, and `.debug_names` tests. Build failures would surface around LLVM DWARF API changes, `DIEAbbrev` allocation, and `DWARFUnitInfo` move behavior. Runtime signals include BOLT warnings about unallocated DIE lookup, missing type units, malformed references, and broken debug-info consumers such as `llvm-dwarfdump` or GDB.
