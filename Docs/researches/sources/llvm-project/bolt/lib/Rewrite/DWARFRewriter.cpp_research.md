# Research: sources/llvm-project/bolt/lib/Rewrite/DWARFRewriter.cpp

## Purpose

`DWARFRewriter.cpp` rewrites DWARF debug information after BOLT changes code layout. It translates address ranges, location lists, line-table references, type units, compile units, split DWARF units, accelerator tables, string tables, range lists, address tables, and `.dwo` outputs so debug information continues to describe the rewritten binary.

## Important APIs and Data Structures

- `translateInputToOutputRanges()` maps `DWARFAddressRange` entries through a `BinaryFunction` and merges output ranges.
- `translateInputToOutputLocationList()` maps debug location-list entries through rewritten function ranges and merges adjacent identical expressions.
- `DIEStreamer : DwarfStreamer` emits compile-unit and type-unit headers plus DIE bodies into object sections.
- `findAttributeInfo()` locates the first matching DWARF attribute among alternatives.
- Helpers such as `getLowPC()`, `getHighPC()`, `getLowAndHighPC()`, `getDIEAddressRanges()`, and `getAsAddress()` normalize DIE address access across forms.
- `DWARFRewriter::updateDebugInfo()` is the top-level debug rewrite driver.
- `updateUnitDebugInfo()` mutates DIEs for CUs, subprograms, lexical scopes, call sites, locations, and low-PC-only entries.
- `updateDWARFObjectAddressRanges()` and `convertToRangesPatchDebugInfo()` maintain `DW_AT_ranges`, low/high PC pairs, and range bases.
- `finalizeTypeSections()`, `finalizeCompileUnits()`, `finalizeDebugSections()`, `writeDWOFiles()`, and `makeFinalLocListsSection()` serialize rewritten debug sections.

## Control Flow

`updateDebugInfo()` exits if `.debug_info` is absent. Otherwise it creates writers for strings, string offsets, address tables, ranges, range lists, location lists, `.debug_aranges`, `.debug_names`, and `.gdb_index`. It builds type units first, records line-table offset patches, partitions compile units to keep cross-CU references together, and processes CUs in batches with optional worker threads for split DWARF units.

For each main CU, `updateUnitDebugInfo()` walks DIEs from `DIEBuilder`. Compile-unit DIEs get translated module ranges, aranges records, range attributes, and patched statement-list offsets. Subprogram DIEs use `BinaryFunction` output ranges and either keep low/high PC pairs or convert to ranges. Lexical blocks, inlined subroutines, try blocks, and catch blocks translate nested ranges within the containing function. Call-site PC attributes are translated through containing functions. Location-list attributes are decoded, translated, and re-added through a debug location writer. Expression/block locations with address-index operations update those indices through the unit's address writer.

After per-unit mutation, compile units and type units are emitted through `DIEStreamer`. Finalization registers updated note sections such as `.debug_str`, `.debug_str_offsets`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, `.debug_loc`, `.debug_addr`, `.debug_abbrev`, `.debug_info`, `.debug_aranges`, and `.debug_names`. Split DWARF handling emits updated `.dwo` files and, for DWP inputs, slices string and string-offset contributions for the relevant CU.

## Dependencies

This file depends heavily on BOLT debug helpers (`DIEBuilder`, `DebugData`, range/location/string/address writers), `BinaryContext`, `BinaryFunction`, `RewriteInstance`, parallel utilities, LLVM DWARF parsing and streaming APIs, MC object emission, object-file section APIs, command-line options, and target endianness/address-size information.

## Integration Points

The rewriter integrates with the code rewrite through `BinaryFunction` input-to-output address translation, `BinaryContext` module range translation, emitted line-table labels, DWO context lookup, and debug-section replacement registration. It also updates `.gdb_index` and optionally `.debug_names`, so debuggers and index consumers see the rewritten unit offsets and ranges.

## Risks

DWARF form handling is broad and fragile: address-index forms, split DWARF inheritance rules, range-base attributes, legacy versus DWARF5 range lists, and DWP string slicing all need exact offsets. Empty output ranges are sometimes represented with zero ranges to preserve debug structure, which must not become misleading executable ranges. Multithreaded DWO processing uses shared writers and mutex-protected writer creation, so ordering assumptions are important. Unsupported location expression operand shapes and unsupported forms emit warnings or errors. Line-table patching assumes type units share statement-list offsets with compile units.

## Test and Build Signals

Tests should cover DWARF4 and DWARF5, split and non-split DWARF, DWO and DWP inputs, type units, address-index forms, low/high PC pairs, range-list DIEs, call-site PC attributes, location lists, expression locations with `DW_OP_addrx` or `DW_OP_GNU_addr_index`, generated `.debug_names`, `.gdb_index`, and `.debug_aranges`. Runtime signals include warnings for corrupt DWARF, missing DWO units, unsupported sections, empty location lists, and type-unit line-table mismatches. Build signals include successful use of LLVM DWARF streamer, object writer, and BOLT debug writer APIs.
