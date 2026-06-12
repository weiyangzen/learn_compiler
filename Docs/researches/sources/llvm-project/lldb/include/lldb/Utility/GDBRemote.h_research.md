# Research: sources/llvm-project/lldb/include/lldb/Utility/GDBRemote.h

## Purpose
`GDBRemote.h` contains helper types for formatting and recording GDB remote protocol traffic. It supports escaped packet byte emission and packet trace metadata.

## Important APIs/Data Structures
`StreamGDBRemote` derives from `StreamString` and adds `PutEscapedBytes` overloads for raw buffers and `llvm::StringRef`. `GDBRemotePacket` records packet type (`invalid`, `send`, `recv`), packet text, binary payload data, packet index, byte count, and timing. It exposes `Clear`, `Dump`, and `GetTypeStr`.

## Control Flow
Code constructing protocol packets writes to `StreamGDBRemote`, which applies GDB-remote escaping for bytes that cannot be sent literally. Packet logging/tracing fills `GDBRemotePacket` instances as messages are sent or received, then dumps them through `Stream`.

## Dependencies
The header depends on `FileSpec`, `StreamString`, LLDB byte-order/public enums, LLVM `raw_ostream`, and standard cstddef, cstdint, string, and vector.

## Integration Points
This utility sits under LLDB's gdb-remote client/server code, packet logging, trace dumps, and transport diagnostics. Its stream base lets packet builders reuse the same formatting infrastructure as other LLDB streams.

## Risks
Protocol correctness depends on exact escaping and byte counts. Binary data must not be double-escaped or interpreted as text accidentally. Packet traces can grow or expose sensitive process data if dumped without filtering.

## Test/Build Signals
Tests should cover escaped byte output, empty and binary payloads, packet type strings, `Clear` behavior, and dump formatting. Integration tests for gdb-remote packet exchange provide the strongest end-to-end signal.
