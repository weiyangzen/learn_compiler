# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFDebugMacro.h

## Purpose
`DWARFDebugMacro.h` declares the parser surface for DWARF macro information. It separates header parsing from entry parsing so callers can learn offset-size state before walking macro opcodes.

## Important APIs/data structures
`DWARFDebugMacroHeader` contains `HeaderFlagMask` values for offset size, debug-line offset presence, and opcode operand table presence. Its public API is `ParseHeader` and `OffsetIs64Bit`. `DWARFDebugMacroEntry` provides the static `ReadMacroEntries` routine that appends parsed macro records into a `DebugMacrosSP`.

## Control flow
Callers parse a header from `.debug_macro`, inspect `OffsetIs64Bit`, then pass that flag plus `.debug_macro`, `.debug_str`, current section offset, `SymbolFileDWARF`, and destination `DebugMacrosSP` into `ReadMacroEntries`. Header internals include private `SkipOperandTable`, which allows the public parser to ignore unsupported custom operand-table content without exposing table details.

## Dependencies
The header depends on `lldb/Core/dwarf.h`, `lldb/Symbol/DebugMacros.h`, `lldb/lldb-types.h`, and forward declarations for `DWARFDataExtractor` and `SymbolFileDWARF`.

## Integration points
The declarations are consumed by `SymbolFileDWARF` macro parsing and by `DWARFDebugMacro.cpp`. `DebugMacrosSP` is the bridge to LLDB's symbol-layer macro representation.

## Risks
The API trusts callers to pass consistent debug section extractors and a non-null macro container. Because `ReadMacroEntries` is static and offset-driven, malformed data can leave the caller's offset advanced to a partially parsed position.

## Test/build signals
Compilation should catch mismatches with `DebugMacrosSP` and `DWARFDataExtractor`. Runtime tests should cover DWARF32 and DWARF64 macro headers, headers with operand tables, string-table-backed macros, and imported macro lists.
