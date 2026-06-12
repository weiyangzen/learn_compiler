# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Breakpad/BreakpadRecords.cpp

## Purpose
This file implements parsing, classification, comparison, and formatting for Breakpad text symbol records used by LLDB's Breakpad symbol-file/object-file support.

## Important APIs/data structures
Important APIs are `Record::classify`, `ModuleRecord::parse`, `InfoRecord::parse`, `FileRecord::parse`, `InlineOriginRecord::parse`, `FuncRecord::parse`, `InlineRecord::parse`, `LineRecord::parse`, `PublicRecord::parse`, `StackCFIRecord::parse`, `StackWinRecord::parse`, and `toString`. Helper templates convert tokens and parse numeric fields.

## Control flow
Record classification consumes the first token and maps it to a record kind, treating unknown leading tokens as line records. Individual parse functions consume tokens in Breakpad format, validate numeric fields and names, and return `std::optional` records. Module IDs are decoded from hex, byte-swapped into LLDB UUID layout, and include Windows age fields only for Win32.

## Dependencies
The implementation depends on LLVM string utilities, `StringSwitch`, endian support, formatting, `Triple`, and LLDB `UUID`/address types.

## Integration points
`ObjectFileBreakpad` uses `ModuleRecord`, `InfoRecord`, and `Record::classify` for header parsing and synthetic section creation. Symbol-file code outside this subset can use the same record parsers for line, function, public, inline, and unwind data.

## Risks
Some constructors in the header tag `FuncRecord` and `PublicRecord` as `Record(Module)`, which is surprising even though parsing and classification return the intended kinds elsewhere. Stack Win parsing supports only FrameData records. Unknown tokens are optimistically classified as line records, so corrupt records may be grouped before full parse failure.

## Test/build signals
Unit tests should cover valid and malformed Breakpad lines for every record type, Windows and non-Windows UUID handling, inline range pairs, CFI init/non-init records, unsupported Stack Win frame types, and round-trip formatting.
