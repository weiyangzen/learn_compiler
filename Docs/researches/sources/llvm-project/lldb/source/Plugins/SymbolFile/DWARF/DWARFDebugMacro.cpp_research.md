# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFDebugMacro.cpp

## Purpose
`DWARFDebugMacro.cpp` implements parsing for DWARF `.debug_macro` headers and macro entries, converting DWARF macro opcodes into LLDB `DebugMacroEntry` objects stored in `DebugMacros`.

## Important APIs/data structures
`DWARFDebugMacroHeader::ParseHeader` reads the version, flags, optional debug-line offset, and optional opcode operands table. `DWARFDebugMacroHeader::SkipOperandTable` skips custom opcode operand descriptors. `DWARFDebugMacroEntry::ReadMacroEntries` reads a macro-entry stream and appends define, undef, start-file, end-file, or import entries to a `DebugMacrosSP`.

## Control flow
Header parsing reads a 16-bit version, an 8-bit flag mask, then uses `OFFSET_SIZE_MASK` to decide whether later offsets are 32 or 64 bits. If the debug-line-offset flag is present, it reads that offset. If an operand table is present, it walks entry count, opcode byte, ULEB operand count, and one form byte per operand.

Macro entry parsing reads one `MacroEntryType` byte and loops until a zero terminator. Define and undef opcodes read a line number and inline C string. `*_strp` variants read a line and string-table offset, then fetch text from `.debug_str`. `DW_MACRO_start_file` reads line and file index. `DW_MACRO_import` recursively asks `SymbolFileDWARF::ParseDebugMacros` for the referenced macro list. Unsupported opcodes stop parsing immediately.

## Dependencies
The implementation uses `DWARFDataExtractor`, `SymbolFileDWARF`, `lldb/Symbol/DebugMacros.h`, and LLVM DWARF macro constants from `llvm::dwarf`.

## Integration points
`SymbolFileDWARF::ParseDebugMacros` is the caller and recursive integration point for imported macro streams. The resulting `DebugMacrosSP` feeds LLDB symbol/debug macro presentation and lookup.

## Risks
Unsupported standard or vendor macro opcodes cause the function to return early, potentially dropping later entries from the same stream. Offset-size handling must match the parsed header. Recursive imports can expose bad offsets or cycles if callers do not guard them.

## Test/build signals
Relevant signals are LLDB DWARF macro tests with inline strings, `.debug_str` references, nested imports, and unknown opcodes. Build signals are normal compilation against LLVM DWARF macro enum names and LLDB `DebugMacroEntry` factory APIs.
