# Research: sources/llvm-project/lldb/source/Core/DumpDataExtractor.cpp

## Purpose
`DumpDataExtractor.cpp` implements generic byte formatting for `lldb_private::DataExtractor`. It converts raw data into booleans, integers, hex, bytes, ASCII, strings, pointers, floats, complex numbers, vectors, instructions, address descriptions, Unicode code points, and optional memory-tag annotations.

## Important APIs/Data Structures
- `DumpDataExtractor` is the main formatter, parameterized by format, item size/count, line width, base address, bitfield metadata, execution context, and memory-tag display flag.
- `DumpHexBytes` is a convenience wrapper for byte-wise hex dumping.
- `GetAPInt` and `DumpAPInt` support integer formatting wider than 64 bits with endian-aware `llvm::APInt`.
- `DumpInstructions` decodes instruction bytes through `Disassembler`.
- `TryDumpSpecialEscapedChar`, `DumpCharacter`, and `DumpFloatingPoint` normalize character and floating-point presentation.
- `GetMemoryTags` and `printMemoryTags` query process memory tag support and append tag text per output line.
- `GetFloatSemantics` asks the target type system for float semantics or falls back to common IEEE formats.

## Control Flow
The main function validates the stream, normalizes pointer item size, optionally fetches memory tags, and delegates instruction formatting immediately. It then iterates items while offsets remain valid and the requested count is not exhausted. At line boundaries it prints prior-line ASCII for `eFormatBytesWithASCII`, memory tags, newlines, and base addresses. A large `switch` handles each `lldb::Format`, advancing the offset through `DataExtractor` reads or recursive calls for vector formats. After the loop it finalizes ASCII and memory tags for the last line and returns the ending offset.

## Dependencies
The file depends on `DataExtractor`, `Stream`, `Address`, `Disassembler`, `ModuleList`, target/process/ABI/memory-region/memory-tag APIs, `SectionLoadList`, LLVM `APInt`/`APFloat`, and LLDB format enums.

## Integration Points
Register dumping, memory reads, expression result formatting, and command output paths use this formatter to present raw bytes consistently. `DumpRegisterValue.cpp` calls it for the basic register value before optional flag-field expansion. Instruction format integrates with disassembler plugins and target execution context. Address-info format integrates with target address resolution and ABI code-address fixing.

## Risks
The function is broad and recursive; changes to one format can affect vector or nested formats. Offset advancement must remain correct for every branch, including error returns and unsupported byte sizes. Endian-sensitive `APInt`, float, pointer, and hex paths need cross-target coverage. Memory-tag display makes live process calls and intentionally consumes errors, which can hide tag retrieval failures. `eFormatCString` prints two opening quote characters before string contents, so any intended output change should be checked against existing tests.

## Test/Build Signals
Tests should cover each public format, invalid item sizes, bitfields, big- and little-endian data, wide integers, NaN/Inf float formatting, target-specific float semantics, bytes-with-ASCII padding, memory tags, address-info resolution, instruction decoding, and vector recursion. Build coverage requires target, memory tagging, disassembler, and LLVM AP number APIs.
