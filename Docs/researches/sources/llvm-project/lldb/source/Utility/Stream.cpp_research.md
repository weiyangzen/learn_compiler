# Research: sources/llvm-project/lldb/source/Utility/Stream.cpp

## Purpose
Implements the base LLDB stream formatting layer. It writes text, binary data, encoded integers, addresses, colored highlights, raw hex, and endian-aware byte sequences through a virtual `WriteImpl` supplied by subclasses.

## Important APIs/Data Structures
`Stream` owns output flags, byte order, indentation level, and a forwarder used by LLVM formatting. Key APIs include `PutCString`, `PutCStringColorHighlighted`, `Printf`, `PrintfVarArg`, `PutSLEB128`, `PutULEB128`, `DumpAddress`, `DumpAddressRange`, indentation helpers, `PutHex*`, `PutMaxHex64`, `PutPointer`, `PutFloat`, `PutDouble`, `PutLongDouble`, `PutRawBytes`, and `PutBytesAsRawHex8`.

## Control Flow
Text operations delegate to `Write`. Binary mode affects null terminators and LEB128 output. Hex output either writes raw bytes in binary mode or ASCII hex otherwise. Raw-byte helpers temporarily force or clear binary mode and reverse byte order when source and destination endianness differ.

## Dependencies
Uses `AnsiTerminal`, `Endian`, `VASprintf`, LLVM formatting, regex, and LEB128 support.

## Integration Points
Commands, diagnostics, dumps, structured descriptions, and packet builders use `Stream` as a common output abstraction. `StreamString` is the in-memory implementation in this work item.

## Risks
Flag mutation in raw-byte helpers must restore prior state correctly. Highlighting constructs regexes on every call. Binary mode changes string and formatting semantics by emitting terminators.

## Test/Build Signals
Tests should cover text vs binary mode, endian reversal, LEB128 output, pointer/address formatting, indentation scopes, color-highlight matching, and raw hex output for each integer width.
