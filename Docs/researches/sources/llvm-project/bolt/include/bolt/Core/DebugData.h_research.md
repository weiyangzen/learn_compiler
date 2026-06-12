# Research: sources/llvm-project/bolt/include/bolt/Core/DebugData.h

## Purpose
`DebugData.h` declares BOLT data structures and writers for representing, patching, and serializing DWARF-related sections. It covers address ranges, location lists, `.debug_ranges`, `.debug_rnglists`, `.debug_aranges`, `.debug_addr`, `.debug_str_offsets`, `.debug_str`, `.debug_loc`, `.debug_loclists`, binary patching, line tables, and compact debug-line row clustering.

## Important APIs and Data Structures
`AttrInfo` and `findAttributeInfo` locate DWARF attribute values, offsets, and sizes. `DebugAddressRange`, `DebugLocationEntry`, `DebugLineTableRowRef`, `CUInfo`, and related vector/map aliases are compact BOLT representations of DWARF concepts. `DebugRangesSectionWriter` serializes DWARF4 range lists, while `DebugRangeListsSectionWriter` handles DWARF5 range lists and integrates with `DebugAddrWriter`. `DebugARangesSectionWriter` collects CU address ranges and writes `.debug_aranges`.

`DebugAddrWriter` and `DebugAddrWriterDwarf5` manage `.debug_addr` indices and address-base updates. `DebugStrOffsetsWriter` emits `.debug_str_offsets`, while `DebugStrWriter` creates and deduplicates debug strings. `DebugLocWriter` and `DebugLoclistWriter` write DWARF4 and DWARF5 location lists. `BinaryPatcher` and `SimpleBinaryPatcher` provide string patching primitives. `DwarfLineTable`, `BinaryDwarfLineEntry`, `ClusteredRows`, and `ClusteredRowsContainer` support line table regeneration and compact row-reference storage.

## Control Flow
Debug rewrite code gathers ranges, addresses, strings, locations, and line rows while processing functions and compile units. Writers usually initialize per unit, accept entries through `addRanges`, `getIndexFromAddress`, `addString`, `updateAddressMap`, or `addList`, then finalize and release buffers for output sections. Patchers collect byte or integer replacements and apply them to copied binary contents. Line tables either merge MC-generated rows with selected input sequences or copy raw input contents.

## Dependencies
The header uses LLVM DWARF context, forms, line tables, MC line-table types, `DIE`, `MCDwarf`, `SMLoc`, raw streams, and BOLT `BinaryContext` and `DIEBuilder`. Mutexes protect writers used during parallel debug-info processing.

## Integration Points
These writers are consumed by DWARF rewriting, `DIEBuilder`, `BinaryContext`, MC emission, and debug section replacement code. `DebugAddrWriter` feeds DWARF5 range/location list writers. `DwarfLineTable::emit` integrates with `MCStreamer`. `ClusteredRows` is stored through `SMLoc` inside `MCInst`, tying disassembled instructions back to debug-line rows.

## Risks
DWARF version differences are a major risk: DWARF4 and DWARF5 range, address, string-offset, and location-list encodings differ. Several classes keep static or shared offset maps and mutex-protected buffers; misuse can introduce races or stale offsets. `ClusteredRows` uses manual allocation and pointer reinterpretation through `SMLoc`, so object lifetime and nonzero size assumptions matter. Patch offsets and old-value sizes must match exact binary contents.

## Test and Build Signals
Useful signals include BOLT DWARF4/DWARF5 debug-info tests, split-DWARF tests, line-table preservation tests, and tools such as `llvm-dwarfdump --verify`. Build signals include LLVM DWARF API changes, MC line-table signature changes, and thread-safety regressions in parallel debug-info mode.
